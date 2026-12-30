# IPsec-Dialup-VPN-Lab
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

<!-- ΣΥΡΕ ΕΔΩ: εικόνα_2.png (02-forticlient-version.png) -->
<img alt="02-forticlient-version" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img width="1750" height="1398" alt="FortiClient" src="https://github.com/user-attachments/assets/e9986267-c8ba-448e-8532-095b7510bcd2" />


## Ρύθμιση IPsec Tunnel & Πολιτικές Firewall

- **Phase 1 & Phase 2 (`Dialup_IPsec`):** IKEv1 Dialup tunnel με NAT-T (`UDP 4500`) και Phase 2 proposal `des-md5 des-sha1`.
- **Δρομολόγηση Client:** Το δίκτυο `10.10.10.0/24` δρομολογείται μέσω του VPN gateway `10.10.100.11` στον εικονικό προσαρμογέα `Ethernet 3`.
- **Firewall Policy:** Επιτρέπει την κίνηση από το tunnel προς το LAN (`10.10.10.0/24`) για δοκιμές ICMP (`ping 10.10.10.1`).
- **Έλεγχος αντικειμένου split tunnel:** Η εντολή `show firewall address Dialup_IPsec_split` επέστρεψε `entry is not found in table` (ο wizard δημιουργεί συνήθως address group `addrgrp` αντί για μεμονωμένο address object).

<!-- ΠΡΟΑΙΡΕΤΙΚΟ GUI SCREENSHOT: 00-ipsec-tunnel-policy.png (VPN -> IPsec Tunnels ή Firewall Policy) -->
<img alt="00-ipsec-tunnel-policy" src="PUT_GITHUB_IMAGE_URL_HERE" />

<!-- ΣΥΡΕ ΕΔΩ: εικόνα.png (01-ipsec-phase2-cli.png) -->
<img alt="01-ipsec-phase2-cli" src="PUT_GITHUB_IMAGE_URL_HERE" />

## Έλεγχος Κίνησης & Διάγνωση Data Plane

- **Εντολές ελέγχου στο FortiGate CLI:**
  - `get system status | grep Version` (επιβεβαίωση `v7.4.13`)
  - `show vpn ipsec phase2-interface Dialup_IPsec` (επιβεβαίωση `des-md5 des-sha1`)
  - `show firewall addrgrp Dialup_IPsec_split` (έλεγχος ομάδας διευθύνσεων split tunnel)
- **Εντολές ελέγχου στα Windows:**
  - `netsh interface ipv4 show neighbors 48` (το `10.10.100.11` εμφανίζεται σε κατάσταση `Stale`)
  - `netsh interface ipv4 show subinterfaces` (πριν και μετά το `ping -l 1000 -n 4 -S 10.10.100.10 10.10.10.1`)
- **Καταγραφή με `pktmon` (CMD διαχειριστή):**
  - `pktmon filter remove`
  - `pktmon filter add -i 192.168.82.129 -t UDP -p 4500`
  - `pktmon start --capture`
  - `pktmon stop` (αποτέλεσμα: `No events lost`)
  - `pktmon etl2txt C:\Windows\System32\PktMon.etl -o C:\Users\<user>\pkt4500.txt` (`Events formatted: 1400`)
- **Αποτέλεσμα δοκιμής:** Τα `Bytes Out` στον `Ethernet 3` αυξήθηκαν κατά **+4.112 bytes** (από `34098` σε `38210`, δηλαδή 4 πακέτα x 1.028 bytes: `1000` δεδομένα + `8` ICMP + `20` IPv4), ενώ τα `Bytes In` έμειναν σταθερά στα `2088` (**+0 bytes**), με `100% packet loss` και `rcvdbyte=0` στα συνοπτικά logs του FortiClient.

<!-- ΣΥΡΕ ΕΔΩ (δίπλα-δίπλα ή ενωμένα σε 1 εικόνα): εικόνα (3).png & εικόνα (4).png (03-subinterfaces-ping-bytes.png) -->
<img alt="03-subinterfaces-ping-bytes-before" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img alt="03-subinterfaces-ping-bytes-after" src="PUT_GITHUB_IMAGE_URL_HERE" />

<!-- ΠΡΟΑΙΡΕΤΙΚΟ: εικόνα (1).png (neighbor 10.10.100.11 Stale) -->
<img alt="03b-ethernet3-neighbor-stale" src="PUT_GITHUB_IMAGE_URL_HERE" />

<!-- ΣΥΡΕ ΕΔΩ: εικόνα (1)_3.png & εικόνα (1)_4.png (04-pktmon-capture.png) -->
<img alt="04-pktmon-start-filter" src="PUT_GITHUB_IMAGE_URL_HERE" />
<img alt="04-pktmon-stop-export" src="PUT_GITHUB_IMAGE_URL_HERE" />

<!-- ΠΡΟΑΙΡΕΤΙΚΟ GUI SCREENSHOT: 05-forticlient-connected.png (Connected, IP 10.10.100.10, Bytes Received: 0 KB) -->
<img alt="05-forticlient-connected" src="PUT_GITHUB_IMAGE_URL_HERE" />

## Troubleshooting & Μαθήματα που Κέρδισα

1. **Μηδενικά εισερχόμενα στο data plane (`rcvdbyte=0`):** Παρότι το tunnel σηκώθηκε κανονικά σε `UDP 4500`, το `ping -l 1000` παρέμεινε σε `100% loss` με `+4.112` bytes Out στον `Ethernet 3` και `0` bytes In, δείχνοντας απώλεια πακέτων ανάμεσα στον εικονικό προσαρμογέα του FortiClient (`7.4.3.6002` + `Windows 11 build 26300` με `DES`/`SHA1`) και το `port1`.
2. **Τρίτο firewall (`McAfee`):** Η Ασφάλεια των Windows είχε γκρίζες επιλογές επειδή το firewall διαχειριζόταν το McAfee (ληγμένη δοκιμαστική έκδοση)· η προσωρινή απενεργοποίηση του εξερχόμενου firewall δεν άλλαξε το αποτέλεσμα (`100% loss`).
3. **`Δεν επιτρέπεται η πρόσβαση` στο `pktmon`:** Το `pktmon` απαιτεί Γραμμή εντολών με δικαιώματα διαχειριστή για να επικοινωνήσει με τον οδηγό καταγραφής `PktMon`.
4. **`FINDSTR: Warning - input file ... is in Unicode format`:** Το `pktmon etl2txt` εξάγει αρχείο κειμένου σε Unicode (UTF-16), το οποίο δεν διαβάζεται από το `findstr`· λύθηκε με χρήση PowerShell (`Select-String -Path 'C:\Users\<user>\pkt4500.txt' -Pattern 'drop'`).
5. **Επόμενα βήματα (εκτός lab):** Δοκιμή άλλης έκδοσης FortiClient VPN (`7.2.x` ή νεότερη `7.4.x`), χρήση SSL VPN ή αναβάθμιση άδειας FortiGate-VM για μετάβαση από `DES`/`SHA1` σε `AES`/`SHA256`.

<!-- ΠΡΟΑΙΡΕΤΙΚΟ: εικόνα_9.png (προειδοποίηση Unicode στο findstr) -->
<img alt="06-findstr-unicode-warning" src="PUT_GITHUB_IMAGE_URL_HERE" />
