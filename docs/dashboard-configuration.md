# GoPhish Dashboard Configuration


## 1. Locate and start GoPhish

The exact installation directory is not yet confirmed; the user previously indicated it was somewhere other than the suggested `/opt/gophish`.

On Kali:

```bash
sudo find /home /opt /usr/local /root -type f -name gophish -executable 2>/dev/null
```

Change to the directory containing the executable and start it:

```bash
cd /actual/path/to/gophish
sudo ./gophish
```

Keep the terminal open. Open:

```text
https://127.0.0.1:3333
```

Do not publish the admin password, database or live configuration file.

## 2. Sending Profile

Go to **Sending Profiles → New Profile**.

| Field | Value |
|---|---|
| Name | `Gmail-Self-Test` |
| Interface | SMTP |
| From | Sender Gmail address controlled by project owner |
| Host | `smtp.gmail.com:587` |
| Username | Sender Gmail address |
| Password | Google App Password, if available |
| Encryption | STARTTLS |
| Ignore certificate errors | Off |

Use a Google-generated App Password, not the normal Gmail password. Google requires 2-Step Verification for App Passwords and may restrict their availability. Never paste the App Password into GitHub, this document, screenshots or chat.

Use GoPhish's **Send Test Email** to send only to the project's own receiving account. Record the actual result.

## 3. Users & Groups

Go to **Users & Groups → New Group**.

- Group: `Self-Phishing-Awareness-Test`
- One recipient only: project owner's own receiving Gmail account.
- Do not add other people.

## 4. Email Template

Go to **Email Templates → New Template**.

- Name: `Self-Phishing-Awareness-Test`
- Subject: `Security Awareness Exercise – Action Required`
- Use `../email-templates/awareness-test-email.md` as the content reference.
- Use the GoPhish `{{.URL}}` placeholder for the campaign link if the GoPhish editor requires it.
- Do not impersonate a real service or request credentials or verification codes.

## 5. Landing Page

Go to **Landing Pages → New Page**.

- Name: `Self-Awareness-Landing-Page`
- Use `../landing-pages/awareness-landing-page.html`.
- Capture Submitted Data: disabled.
- Capture Passwords: disabled.
- Redirect To: leave blank.

The educational page itself should display the awareness explanation. It contains no login form.

## 6. Landing-page address

Previously planned:
- Listener port: `8080`
- Kali Host-Only IP: `192.168.56.104` (verify)
- Campaign URL: `http://192.168.56.104:8080` (use only after reachability test)

A listener binding address and a campaign URL are not the same setting. Keep the admin service on localhost. Use the private Kali Host-Only address for access from Windows only after verifying connectivity.

## 7. Campaign

Go to **Campaigns → New Campaign**.

- Name: `Self-Phishing-Test-December-2026`
- Email Template: `Self-Phishing-Awareness-Test`
- Landing Page: `Self-Awareness-Landing-Page`
- Sending Profile: `Gmail-Self-Test`
- Group: `Self-Phishing-Awareness-Test`
- URL: http://192.168.56.104:8080/?rid=mcutOiW

Check the recipient count before launch: exactly one self-owned recipient.

## 8. Configuration checklist

- [ ] SMTP test performed and result recorded.
- [ ] Recipient group has one self-owned address.
- [ ] Email template saved.
- [ ] Landing page saved.
- [ ] Credential capture disabled.
- [ ] Redirect left blank.
- [ ] Windows-to-Kali connectivity verified.
- [ ] Campaign configuration reviewed.
