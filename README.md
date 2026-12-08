# Using-Wireshark---analyzing-web-browser-artifacts-email-header-analysis
## AIM:
To use Wireshark to analyze web browser activities and inspect email headers from captured network traffic.
## Architecture Diagram:
```mermaid
flowchart TD
    A[User System] --> B[Web Browser]
    A --> C[Email Client]
    B --> D[Network Traffic]
    C --> D
    D --> E[Wireshark Capture Engine]
    E --> F[Protocol Decoders HTTP SMTP IMAP POP]
    F --> G[Browser Artifacts URLs Cookies Auth]
    F --> H[Email Headers Source IP Server Timestamps]
    G --> I[Findings and Reports]
    H --> I
```
## DESIGN STEPS:
### Step 1:
- Install Wireshark and ensure correct network adapter selection.
- Enable packet capturing for your active interface (Wi-Fi/Ethernet).

### Step 2:
**Web Browser Artifact Analysis**
- Open a browser and visit websites with login forms (use dummy credentials).
- In Wireshark, filter traffic with:
    - ```http``` for normal HTTP requests
    - ```http.cookie``` for cookies
    - ```http.authbasic``` for basic authentication
- Identify:
    - URLs visited
    - GET/POST requests
    - Cookies & session IDs
    - Credentials (if plaintext HTTP is used)
### Step 3:
- Capture email traffic by sending/receiving emails (dummy mail server or provided PCAP).
- Use filters:
    - ```smtp``` (Simple Mail Transfer Protocol)
    - ```pop``` / ```imap``` (for received mail)
- Inspect email headers:
    - Source IP
    - Mail server hostname
    - Timestamps
    - Possible forged headers
## PROGRAM:
```mermaid
flowchart TD
    A[Start Wireshark Capture] --> B[Generate Traffic: Web Browsing & Emails]
    B --> C[Apply Protocol Filters: HTTP/SMTP/IMAP/POP]
    C --> D[Extract Browser Artifacts: URLs, Cookies, Credentials]
    C --> E[Analyze Email Headers: Source, Server, Metadata]
    D --> F[Save Findings]
    E --> F[Save Findings]
    F --> G[Generate Digital Forensic Report]
```

## OUTPUT:
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d6582047-88ba-47ca-8f56-6afc277f00e0" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/574eb272-6002-4fc0-982a-7aafb366ef55" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d14a8f19-8a33-45d1-830e-19a8a4245c6a" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2837abcc-532f-4759-82f4-289c0d9752c6" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/adbbf505-c393-447e-9973-3ee9419b0378" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/4ef2506b-bc87-4563-ae5e-641c7a5a5fb5" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/55ba2558-e2ba-467a-bbef-d26e2ba7ca1e" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c1438391-b335-43a7-904f-9c3490f8f1b1" />



Captured Web Activity and Email Header Information

## RESULT:
Web browser artifacts and email headers were successfully analyzed using Wireshark.

