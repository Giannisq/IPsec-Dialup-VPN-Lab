# IPsec Dialup VPN Lab (FortiGate-VM64 & FortiClient VPN)

Πρακτικό lab ασφάλειας δικτύου σε **VMware Workstation Pro** με υλοποίηση **IPsec Dialup VPN** (IKEv1, forced NAT-T στο `UDP 4500`) ανάμεσα σε **FortiGate-VM64** και **Windows 11 FortiClient VPN**, με έμφαση στη δρομολόγηση, στις πολιτικές firewall και στη διάγνωση του data plane με `netsh` και `pktmon`.

## Αρχιτεκτονική & Δικτύωση

- **Firewall:** FortiGate-VM64 (`v7.4.13,build2933,260929 (GA.M)`) σε VMware Workstation Pro
- **VPN Client:** FortiClient VPN (`7.4.3.6002`, Zero Trust Fabric Agent - free edition) σε Windows 11 64-bit (`build 26300`)
- **Interfaces & Subnets:**
  - `port1` (WAN / NAT): IP `192.168.82.129` | Host `VMnet8`: `192.168.82.1`
  - `port2` (LAN target): `10.10.10.1/24`
  - `Ethernet 3` (Fortinet Virtual Ethernet Adapter, `MTU 1392`): Client IP `10.10.100.10`, VPN gateway `10.10.100.11` (MAC `00-09-0f-fe-00-77`)

> **Σημείωση:** Λόγω Evaluation άδειας στο FortiGate-VM64, η κρυπτογράφηση του tunnel περιορίζεται σε `DES`/`SHA1` (και `des-md5`).

<!-- ΣΥΡΕ ΕΔΩ: εικόνα_5.png (FortiClient VPN 7.4.3.6002) -->
<img alt="01-forticlient-version" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1750" height="1398" alt="FortiClient" src="https://github.com/user-attachments/assets/21705717-11b7-4be2-a46c-826df3e3bd10" />



## Ρύθμιση IPsec Tunnel & Πολιτικές Firewall

- **Phase 1 & Phase 2 (`Dialup_IPsec`):** IKEv1 Dialup tunnel με NAT-T (`UDP 4500`) και Phase 2 proposal `des-md5 des-sha1`.
- **Δρομολόγηση Client:** Το δίκτυο `10.10.10.0/24` δρομολογείται μέσω του VPN gateway `10.10.100.11` στον εικονικό προσαρμογέα `Ethernet 3`.
- **Firewall Policy (`vpn_Dialup_IPsec_remote (3)`):** `Dialup_IPsec` -> `port2`, Source `Dialup_IPsec_range`, Destination `Dialup_IPsec_split`, Service `ALL`, Action `ACCEPT`, NAT ενεργό, Log `All` (`0 B` καταγεγραμμένη κίνηση).
- **Split Tunnel Object (`Dialup_IPsec_split`):** Η εντολή `show firewall address Dialup_IPsec_split` επέστρεψε `entry is not found in table`· ο VPN wizard το δημιουργεί ως `addrgrp` με μέλος `"port2 address"`.

<!-- ΣΥΡΕ ΕΔΩ: εικόνα (1)_4.png (Firewall Policy vpn_Dialup_IPsec_remote με 0 B) -->
<img alt="02-ipsec-policy" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="2559" height="1282" alt="Screenshot 2026-12-30 at 10-08-05 FortiGate - FGVMEVWZK8UUBV5F" src="https://github.com/user-attachments/assets/c2a6cadf-ea03-45dd-b74a-0a071245c85f" />


<!-- ΣΥΡΕ ΕΔΩ: εικόνα (2).png (show vpn ipsec phase2-interface Dialup_IPsec) -->
<img alt="03-ipsec-phase2-cli" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1034" height="290" alt="IPsec version show" src="https://github.com/user-attachments/assets/c03f606a-abf1-4821-a1bb-0573f5cb9c3f" />


<!-- ΣΥΡΕ ΕΔΩ: εικόνα_6.png (Version + address vs addrgrp Dialup_IPsec_split) -->
<img alt="04-cli-version-split-addrgrp" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1010" height="494" alt="η έκδοση v7 4 13, το entry is not found in table (για το address) και το πραγματικό group (addrgrp)" src="https://github.com/user-attachments/assets/4b5bd2a0-5e44-4fe5-87f8-17ac2609ad54" />


## Έλεγχος Κίνησης & Διάγνωση Data Plane

- **Εντολές ελέγχου στο FortiGate CLI:**
  - `get system status | grep Version` (επιβεβαίωση `v7.4.13`)
  - `show vpn ipsec phase2-interface Dialup_IPsec` (επιβεβαίωση `des-md5 des-sha1`)
  - `show firewall address Dialup_IPsec_split` / `show firewall addrgrp Dialup_IPsec_split` (επιβεβαίωση split tunnel group)
- **Εντολές ελέγχου στα Windows:**
  - `netsh interface ipv4 show neighbors "Ethernet 3"` (το `10.10.100.11` σε κατάσταση `Stale`)
  - `netsh interface ipv4 show subinterfaces` (πριν και μετά το `ping -l 1000 -n 4 -S 10.10.100.10 10.10.10.1`)
- **Καταγραφή με `pktmon` (CMD διαχειριστή):**
  - `pktmon filter remove`
  - `pktmon filter add -i 192.168.82.129 -t UDP -p 4500`
  - `pktmon start --capture`
  - `pktmon stop` (`C:\Users\Public\PktMon.etl`, `No events lost`)
  - `pktmon etl2txt PktMon.etl -o pkt4500.txt` (`Events formatted: 1303`)
  - `pktmon filter remove` (`Removed all filters`)
- **Αποτέλεσμα δοκιμής:** Τα `Bytes Out` στον `Ethernet 3` αυξήθηκαν κατά **+4.112 bytes** (από `52211` σε `56323`, δηλαδή 4 πακέτα x 1.028 bytes: `1000` δεδομένα + `8` ICMP + `20` IPv4), ενώ τα `Bytes In` έμειναν σταθερά στα `2781` (**+0 bytes**), με `100% packet loss`. Αντίστοιχα, στον FortiClient (`Lab_IPsec`, `Duration 00:09:59`) καταγράφηκαν `Bytes Sent: 7.5 KB` και `Bytes Received: 0 KB`.

<!-- ΣΥΡΕ ΕΔΩ: εικόνα (2)_2.png (FortiClient Connected, 0 KB Received / 7.5 KB Sent) -->
<img alt="05-forticlient-connected" src="PUT_GITHUB_IMAGE_URL_HERE"/>
  <img width="1750" height="1392" alt="05-forticlient-connected" src="https://github.com/user-attachments/assets/d13f17c2-fae6-4d92-8035-956d06340fb7" />


<!-- ΣΥΡΕ ΕΔΩ: εικόνα (1)_5.png (neighbor 10.10.100.11 Stale) -->
<img alt="06-ethernet3-neighbor-stale" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1224" height="488" alt="06-ethernet3-neighbor-stale" src="https://github.com/user-attachments/assets/086bfd03-f017-41b1-9878-25acebce94a1" />




<!-- ΣΥΡΕ ΕΔΩ: εικόνα (3).png & εικόνα (4).png (subinterfaces πριν/μετά το ping) -->
<img alt="07-subinterfaces-before-ping" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1760" height="958" alt="Στιγμιότυπο οθόνης 2026-12-30 101207" src="https://github.com/user-attachments/assets/1ef5b18e-244a-4570-a129-ad007198cdaf" />

<img alt="08-subinterfaces-after-ping" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1714" height="538" alt="Στιγμιότυπο οθόνης 2026-12-30 101224" src="https://github.com/user-attachments/assets/f6f6ab92-3d6e-458d-960a-d60ef4b65561" />


<!-- ΣΥΡΕ ΕΔΩ: εικόνα (3)_2.png & εικόνα (4)_2.png (pktmon start / stop / etl2txt) -->
<img alt="09-pktmon-start-filter" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="932" height="730" alt="04-pktmon-start-filter" src="https://github.com/user-attachments/assets/fb834dd2-2868-4830-948a-f21b589c2e88" />

<img alt="10-pktmon-stop-export" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="820" height="414" alt="04-pktmon-stop-export" src="https://github.com/user-attachments/assets/14b0c3e6-6551-4511-bb5d-06afca5f3839" />


## Troubleshooting & Μαθήματα που Κέρδισα

1. **Μηδενικά εισερχόμενα στο data plane (`Bytes Received: 0 KB`):** Παρότι το tunnel σηκώθηκε κανονικά σε `UDP 4500`, το `ping -l 1000` παρέμεινε σε `100% loss` με `+4.112` bytes Out στον `Ethernet 3` και `+0` bytes In (και `0 B` στην πολιτική `vpn_Dialup_IPsec_remote`), δείχνοντας απώλεια πακέτων ανάμεσα στον εικονικό προσαρμογέα του FortiClient (`7.4.3.6002` + `Windows 11 build 26300` με `DES`/`SHA1`) και το `port1`.
2. **Τρίτο firewall (`McAfee`):** Η Ασφάλεια των Windows είχε γκρίζες επιλογές επειδή το firewall διαχειριζόταν το McAfee (ληγμένη δοκιμαστική έκδοση)· η προσωρινή απενεργοποίησή του δεν άλλαξε το αποτέλεσμα (`100% loss`).
3. **`Δεν επιτρέπεται η πρόσβαση` στο `pktmon`:** Το `pktmon` απαιτεί Γραμμή εντολών με δικαιώματα διαχειριστή για να επικοινωνήσει με τον οδηγό καταγραφής `PktMon`.
4. **`FINDSTR: Warning - input file ... is in Unicode format`:** Το `pktmon etl2txt` εξάγει αρχείο κειμένου σε Unicode (UTF-16), το οποίο δεν διαβάζεται από το `findstr`· λύθηκε με χρήση PowerShell (`Select-String -Path 'C:\Users\Public\pkt4500.txt' -Pattern 'drop'`).
5. **Επόμενα βήματα (εκτός lab):** Δοκιμή άλλης έκδοσης FortiClient VPN (`7.2.x` ή νεότερη `7.4.x`), χρήση SSL VPN ή αναβάθμιση άδειας FortiGate-VM για μετάβαση από `DES`/`SHA1` σε `AES`/`SHA256`.
