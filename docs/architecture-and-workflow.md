# Phishing Simulation Architecture and Workflow

## 1. Purpose

The system demonstrates a controlled phishing-awareness assessment using GoPhish. It provides a safe way to inspect a simulated email, review its destination and learn indicators of social engineering.

## 2. Architecture

```text
Sender Gmail account
       |
       | Gmail SMTP: smtp.gmail.com:587 / STARTTLS
       v
GoPhish on Kali Linux (VirtualBox)
       |
       | campaign message containing private lab URL
       v
Recipient Gmail account
       |
       | Microsoft Edge on Windows host
       v
Kali-hosted educational awareness page
       |
       v
GoPhish campaign event review
       |
       v
Evidence, analysis and recommendations
```

## 3. Components

| Component | Function |
|---|---|
| Kali Linux | Hosts GoPhish and the landing page |
| GoPhish | Manages group, email template, landing page, SMTP profile and campaign events |
| Gmail SMTP | Delivers the test email |
| Receiving Gmail | Receives the authorised self-test |
| Windows / Edge | Opens the mailbox and local awareness page |
| VirtualBox Host-Only | Private network path between Windows and Kali |

## 4. Network notes

Previously discussed lab values:
- Kali Host-Only IP: `192.168.56.104`
- GoPhish admin dashboard: `https://127.0.0.1:3333`
- Landing-page port: `8080`
- Planned lab URL: `http://192.168.56.104:8080`

These values must be verified; the IP may change. On Kali:

```bash
ip -br addr
```

From Windows PowerShell, after the listener is running:

```powershell
Test-NetConnection <KALI_HOST_ONLY_IP> -Port 8080
```

The campaign URL uses the Kali Host-Only address, not Windows `127.0.0.1`. Keep the admin service restricted to localhost. Do not use router port forwarding or public exposure.

## 5. Workflow stages

1. Research phishing techniques and indicators.
2. Prepare the isolated lab and document its architecture.
3. Configure GoPhish and Gmail SMTP.
4. Create the self-owned recipient group.
5. Prepare an awareness email and educational landing page.
6. Verify private network connectivity.
7. Run the authorised single-recipient test.
9. Review GoPhish events and record observations.
10. Complete the detection guide and email-security recommendations.
11. Capture evidence and prepare the final report.

## 6. Scope and limitations
1. No Real-World Phishing Campaigns:The project does not involve sending deceptive emails to unsuspecting individuals or conducting unauthorised phishing activities.
2. No Collection of Real Credentials: The simulation is designed for awareness assessment and does not collect, store, or process participants' actual passwords or sensitive personal information.
3. Limited Testing Environment: The simulation is conducted in a controlled laboratory environment and does not represent the full complexity of a real enterprise email network.
