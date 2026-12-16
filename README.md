# Phishing Awareness and Email Security Assessment System

**Project title:** Design and Implementation of a Phishing Awareness and Email Security Assessment System

## Project alignment

This repository is structured around the supplied capstone brief. It documents a controlled, authorised awareness exercise and the supporting research, technical implementation, analysis, educational guide and email-security recommendations.

**Actual lab scope:** GoPhish runs on Kali Linux in VirtualBox. The project owner uses one Gmail account as the sender and a second Gmail account as the recipient. The receiving mailbox is opened in Microsoft Edge on the Windows host. The landing page is an educational page hosted by Kali. The exercise is restricted to the project owner's own accounts.

**Safety controls:** This is not a credential-harvesting exercise. Credential/password capture is disabled; the landing page contains no login form; no passwords, one-time codes, cookies or tokens are requested or collected. Do not add non-consenting recipients or expose the GoPhish admin interface publicly.

## How this repository maps to the lecturer's brief

| Lecturer's requirement | Repository location / evidence |
|---|---|
| Research common phishing techniques | `docs/phishing-techniques-and-indicators.md` |
| Identify common indicators | `docs/phishing-techniques-and-indicators.md`, `guides/phishing-detection-awareness-guide.md` |
| Set up controlled environment | `docs/architecture-and-workflow.md`, `docs/dashboard-configuration.md` |
| Develop sample awareness scenarios | `scenarios/README.md`, `scenarios/scenario-matrix.csv` |
| Conduct authorised simulation | `docs/testing-and-results.md`, `evidence/` |
| Analyse responses and awareness | `docs/response-analysis.md`, `results/` |
| Develop educational detection guide | `guides/phishing-detection-awareness-guide.md` |
| Recommend email security controls | `docs/email-security-recommendations.md` |
| Simulation architecture | `docs/architecture-and-workflow.md` |
| Sample scenarios | `scenarios/` |
| Results and analysis | `results/`, `docs/response-analysis.md` |
| Final assessment report | `docs/final-report-template.md` |

## Actual technical environment

| Component | Configuration |
|---|---|
| Attacker/test VM | Kali Linux in VirtualBox |
| Simulation platform | GoPhish |
| Email delivery | Gmail SMTP, `smtp.gmail.com:587`, STARTTLS |
| Sender | Project owner's sender Gmail account |
| Recipient | Project owner's second Gmail account |
| Recipient device | Windows host, Microsoft Edge |
| Landing page | Educational HTML page hosted by Kali |
| Previous Kali Host-Only IP | `192.168.56.104` — verify before use |
| Previous planned landing-page port | `8080` |
| GoPhish admin dashboard | `https://127.0.0.1:3333` |
| Mailpit | Not used in the completed Gmail-based test |

The real email addresses and App Password are deliberately excluded from this public repository. Enter them locally in GoPhish only. Never commit an App Password, GoPhish database, live `config.json`, raw mailbox export or unredacted email headers.

## Repository structure

```text
Phishing-Awareness-Email-Security-Project/
├── .github/workflows/validate-project.yml
├── docs/
│   ├── architecture-and-workflow.md
│   ├── dashboard-configuration.md
│   ├── phishing-techniques-and-indicators.md
│   ├── testing-and-results.md
│   ├── response-analysis.md
│   ├── email-security-recommendations.md
│   ├── security-and-privacy.md
│   ├── final-report-template.md
│   └── references.md
├── guides/
│   └── phishing-detection-awareness-guide.md
├── scenarios/
│   ├── README.md
│   └── scenario-matrix.csv
├── email-templates/
│   └── awareness-test-email.md
├── landing-pages/
│   └── awareness-landing-page.html
├── evidence/
│   ├── README.md
│   └── screenshots/.gitkeep
└── results/
    ├── README.md
    ├── results-log.csv
    └── participant-response-template.csv
```

## Quick workflow

1. Review the research and safety documents.
2. Start GoPhish on Kali and verify the current Host-Only IP.
3. Configure Gmail SMTP with a Google App Password, if supported by the account.
4. Create a group containing only the project owner's receiving Gmail address.
5. Create the clearly identified awareness email and educational landing page.
6. Keep both credential-capture options disabled and leave the redirect field blank.
7. Verify Windows-to-Kali connectivity.
8. Run the one-recipient self-test.
9. Record only observed results and capture redacted screenshots.
10. Complete the awareness guide, response analysis and recommendations.
11. Run the GitHub Actions validation workflow.

Detailed instructions are in `docs/`.

## GitHub Actions

The workflow validates repository structure, parses the HTML landing page and checks tracked text files for some obvious hard-coded secret patterns. It does not launch GoPhish, send email, access Gmail or conduct a campaign.

## Mailpit status

Mailpit was part of earlier planning but was not used for the Gmail-based exercise described here. It is documented as **not used in the completed test**, not as a completed activity or result.

## Academic integrity

Use the report template to distinguish:
- **Completed:** supported by your own screenshots, logs or observations.
- **Planned / optional:** not yet performed.
- **Not applicable:** outside the actual scope.

Do not invent participant numbers, click rates or delivery results. A self-test with one recipient demonstrates technical operation only; it does not establish the awareness level of a wider population.