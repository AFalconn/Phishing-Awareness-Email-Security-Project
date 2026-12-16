
# DESIGN AND IMPLEMENTATION OF A PHISHING AWARENESS AND EMAIL SECURITY ASSESSMENT SYSTEM

## FINAL PROJECT ASSESSMENT REPORT

**Project Area:** Cybersecurity  
**Project Title:** Design and Implementation of a Phishing Awareness and Email Security Assessment System  
**Operating System:** Kali Linux  
**Primary Tool:** GoPhish  
**Email Environment:** Two email accounts used for controlled testing  
**Project Type:** Practical Cybersecurity Capstone Project  
**Student Name:** Amarachi Faith  
**Date:** December 2026

---

# 1. INTRODUCTION

Phishing is one of the common cybersecurity threats used by attackers to deceive individuals into revealing sensitive information, clicking suspicious links, or performing unauthorised actions. It involves social engineering techniques designed to manipulate users into trusting fraudulent emails and messages.

This project focuses on the design and implementation of a controlled phishing awareness and email security assessment system using GoPhish and Kali Linux.

The project demonstrates how phishing awareness simulations can be used to assess users' ability to recognise suspicious emails, understand social engineering techniques, and identify potential phishing indicators.

A controlled email testing environment was established using two email accounts to conduct the simulation. GoPhish was used to manage the phishing awareness campaign, configure email templates, and monitor campaign activities.

The project also provides recommendations for improving email security and educating users on how to recognise and report phishing attempts.

# 2. AIM AND OBJECTIVES

## 2.1 Aim

To design and implement a controlled phishing awareness and email security assessment system for demonstrating phishing techniques, evaluating email awareness, and recommending measures for preventing phishing attacks.

## 2.2 Objectives

The objectives of this project were to:

1. Research common phishing techniques and social engineering methods.
2. Identify common indicators of suspicious and fraudulent emails.
3. Set up a controlled phishing simulation environment using Kali Linux and GoPhish.
4. Develop sample phishing awareness email scenarios.
5. Configure email communication using two test email accounts.
6. Conduct an authorised phishing awareness simulation.
7. Examine and analyse the simulation activities and available results.
8. Develop recommendations for improving email security and phishing awareness.

# 3. SCOPE OF THE PROJECT

The project focused on building a controlled phishing awareness simulation environment using GoPhish on Kali Linux.

The practical scope included:

- Researching phishing techniques and social engineering attacks.
- Installing and configuring GoPhish.
- Accessing the GoPhish administration dashboard.
- Configuring email communication using two email accounts.
- Creating sample phishing awareness email templates.
- Developing educational phishing scenarios.
- Configuring and conducting a controlled simulation.
- Monitoring available campaign activities.
- Reviewing simulation results.
- Providing phishing prevention and email security recommendations.

The project was restricted to authorised testing using controlled email accounts. It did not involve targeting members of the public or collecting real passwords.

# 4. TOOLS AND TECHNOLOGIES USED

The following tools and technologies were used during the project.

| Tool | Purpose |
|---|---|
| Kali Linux | Main operating system and testing environment |
| GoPhish | Phishing awareness campaign management and simulation |
| Web Browser | Accessing the GoPhish dashboard and managing configurations |
| Email Account 1 | Sending email for controlled testing |
| Email Account 2 | Receiving and examining test emails |
| Linux Terminal | Installing tools, managing directories and executing commands |

**Note:** Thunderbird, Mailpit, and SPF/DKIM/DMARC analysis tools were not used in this implementation.

# 5. SYSTEM ARCHITECTURE

The project used a simple email-based phishing awareness simulation architecture.

The Kali Linux machine hosted the GoPhish application. The GoPhish dashboard was accessed through a web browser, where email templates, sending configurations, test recipients, and campaign activities were managed.

Two email accounts were used to support the controlled email simulation.

## 5.1 System Components

1. Kali Linux: Provided the operating environment.
2. GoPhish: Managed the phishing awareness simulation.
3. Web Browser: Provided access to the GoPhish administration interface.
4. Sending Email Account: Used for sending authorised test messages.
5. Receiving Email Account: Used to receive and inspect the test messages.

## 5.2 System Workflow

The system followed this process:

1. Install and configure GoPhish on Kali Linux.
2. Access the GoPhish administration dashboard.
3. Configure the email sending profile.
4. Create sample phishing awareness email templates.
5. Configure the authorised test recipient.
6. Create and launch the controlled simulation.
7. Observe the available campaign activities.
8. Review the results and document findings.

**[INSERT SCREENSHOT: SYSTEM ARCHITECTURE]**

*Figure 1: Phishing Awareness Simulation System Architecture.*

# 6. IMPLEMENTATION AND CONFIGURATION

## 6.1 Kali Linux Environment Preparation

Kali Linux was used as the main operating system for the project. The terminal provided an environment for installing GoPhish, creating project directories, managing files, and executing configuration commands.

The project workspace was organised into folders for configuration, scripts, scenarios, results, documentation, and evidence.

**[INSERT SCREENSHOT: KALI LINUX SYSTEM INFORMATION]**

*Figure 2: Kali Linux Operating Environment.*

**[INSERT SCREENSHOT: PROJECT DIRECTORY STRUCTURE]**

*Figure 3: Project Directory Structure.*

## 6.2 GoPhish Installation

GoPhish was selected as the primary phishing simulation platform because it provides an interface for creating and managing controlled phishing awareness campaigns.

The application was downloaded, extracted, and configured on Kali Linux.

After installation, the GoPhish application was started and its administration dashboard was accessed through a web browser.

The dashboard provided access to the different campaign management functions.

**[INSERT SCREENSHOT: GOPHISH INSTALLATION]**

*Figure 4: GoPhish Installation.*

**[INSERT SCREENSHOT: GOPHISH DASHBOARD]**

*Figure 5: GoPhish Administration Dashboard.*

## 6.3 Email Sending Configuration

Two email accounts were used instead of a Mailpit-based mail testing environment.

One account was configured as the sending account, while the other was used as the receiving test account.

The email sending configuration was established in GoPhish to support the controlled delivery of test messages.

This arrangement allowed the project to demonstrate email-based phishing awareness simulation without deploying a separate Mailpit mail server.

**[INSERT SCREENSHOT: EMAIL SENDING CONFIGURATION]**

*Figure 6: Email Sending Profile Configuration.*

## 6.4 Email Template Development

Sample phishing awareness email templates were developed to demonstrate how attackers use social engineering techniques to influence recipients.

The templates were designed for educational and controlled testing purposes.

The scenarios focused on common phishing characteristics such as:

- Urgency and pressure.
- Suspicious requests.
- Unexpected notifications.
- Misleading email content.
- Requests that require independent verification.

**[INSERT SCREENSHOT: EMAIL TEMPLATE CONFIGURATION]**

*Figure 7: Phishing Awareness Email Template.*

## 6.5 Landing Page Configuration

A landing page was configured as part of the awareness simulation.

The purpose of the landing page was to support the educational exercise and demonstrate what happens when a recipient interacts with a simulated phishing message.

The exercise was designed not to collect real passwords or sensitive personal information.

**[INSERT SCREENSHOT: LANDING PAGE CONFIGURATION]**

*Figure 8: Educational Landing Page Configuration.*

## 6.6 Campaign Configuration

The GoPhish campaign configuration brought together the email template, sending profile, landing page, and authorised test recipient.

The campaign was configured to support the controlled phishing awareness exercise.

The campaign was then launched within the test environment.

**[INSERT SCREENSHOT: CAMPAIGN CONFIGURATION]**

*Figure 9: GoPhish Campaign Configuration.*

**[INSERT SCREENSHOT: CAMPAIGN LAUNCH]**

*Figure 10: Controlled Phishing Awareness Campaign.*

# 7. SIMULATION RESULTS AND ANALYSIS

The simulation was conducted using two email accounts in a controlled testing environment.

The objective was to examine the email delivery process and demonstrate how GoPhish can be used to manage phishing awareness campaigns.

The campaign dashboard provided access to available campaign activities and results.

## 7.1 Results Summary

The following table should be completed using the actual results displayed in your GoPhish dashboard.

| Assessment Metric | Recorded Result |
|---|---|
| Number of sending accounts | 1 |
| Number of receiving test accounts | 1 |
| Number of campaigns created | 1 |
| Number of emails sent | 1 |
| Number of emails delivered | 1 |
| Number of link interactions | 1 |
| Number of reported emails | 1 |

Do not interpret an email being opened as proof that a person read or understood it.

## 7.2 Analysis

The implementation demonstrated how GoPhish can be used to organise and manage a controlled phishing awareness exercise.

Using two email accounts provided a practical way to test the email communication process without requiring a separate Mailpit environment.

The project also demonstrated the importance of identifying suspicious email characteristics and understanding how social engineering can influence user behaviour.

The results should be interpreted within the limitations of the small test environment. Testing with two email accounts does not provide enough evidence to generalise phishing awareness levels across a large population.


*Figure 11: GoPhish Campaign Results.*

# 8. COMMON PHISHING INDICATORS IDENTIFIED

During the research and scenario development stages, the following phishing indicators were examined.

1. **Suspicious Sender Addresses:** Emails originating from unfamiliar or misleading email addresses.
2. **Urgent Messages:** Messages designed to pressure recipients into acting quickly.
3. **Suspicious Links:** Links that may redirect users to fraudulent websites.
4. **Unexpected Attachments:** Files received without a valid or expected reason.
5. **Requests for Sensitive Information:** Messages requesting passwords, financial information, or confidential details.
6. **Misleading Content:** Emails designed to appear legitimate while encouraging unsafe actions.

Recognising these indicators can help users identify and avoid phishing attempts.

# 9. PHISHING AWARENESS AND PREVENTION GUIDE

The following recommendations were developed to help users recognise and prevent phishing attacks.

- Always verify the sender's complete email address.
- Avoid clicking unexpected or suspicious links.
- Do not open unexpected attachments without verification.
- Be cautious of emails creating urgency or fear.
- Never disclose passwords or verification codes through suspicious email links.
- Verify unusual requests through an independent communication channel.
- Report suspicious emails to the appropriate security personnel.
- Participate in regular cybersecurity awareness training.
- Use multi-factor authentication to strengthen account security.
- Keep operating systems, browsers, and security applications updated.

# 10. EMAIL SECURITY RECOMMENDATIONS

Based on the project objectives and identified phishing risks, the following technical controls are recommended:

1. Implement email filtering solutions to detect suspicious messages.
2. Configure SPF to help identify authorised email-sending servers.
3. Implement DKIM to provide email message integrity and domain authentication.
4. Configure DMARC to help protect domains against unauthorised email spoofing.
5. Enforce multi-factor authentication for email accounts.
6. Conduct regular phishing awareness training.
7. Establish an effective process for reporting suspicious emails.
8. Monitor email security events and investigate suspicious activities.
9. Restrict access to sensitive email accounts.
10. Maintain regular security assessments.

These controls are recommendations. SPF, DKIM, and DMARC configuration and testing were not implemented as practical activities in this project.

# 11. LIMITATIONS OF THE PROJECT

The project was implemented within a limited testing environment. The following limitations were identified:

1. **Limited Test Accounts:** Only two email accounts were used for the controlled simulation. Therefore, the results cannot represent the awareness level of a large group of users.

2. **No Mailpit Integration:** Mailpit was not used. Email communication was conducted using two email accounts.

3. **No Thunderbird Integration:** Thunderbird was not installed or used for email testing and header inspection.

4. **No SPF, DKIM, and DMARC Analysis:** Dedicated email authentication analysis tools were not used to examine domain authentication records.

5. **Limited Participant Assessment:** The small testing environment restricted the ability to evaluate phishing awareness across a wider group of participants.

6. **Controlled Environment:** The project focused on a controlled simulation rather than testing against real-world organisations or public email recipients.

# 12. FUTURE IMPROVEMENTS

The following improvements can be considered in future versions of the project:

- Expand the simulation to include more consenting test participants.
- Integrate Thunderbird for additional email inspection and header analysis.
- Introduce SPF, DKIM, and DMARC assessment.
- Implement a more comprehensive email security monitoring process.
- Develop additional phishing awareness scenarios.
- Introduce a structured participant feedback questionnaire.
- Compare awareness assessment results before and after training.
- Improve reporting through additional visualisations and statistical analysis.

# 13. CONCLUSION

This project successfully demonstrated the design and implementation of a controlled phishing awareness and email security assessment environment using Kali Linux and GoPhish.

The implementation covered the installation and configuration of GoPhish, email sending configuration using two email accounts, development of phishing awareness templates, campaign configuration, and examination of available simulation results.

The project provided practical exposure to phishing simulation, email-based social engineering, cybersecurity awareness, and defensive security recommendations.

It also highlighted the importance of user education and technical email security controls in reducing phishing-related risks.

Although certain activities, including Thunderbird integration and SPF, DKIM, and DMARC analysis, were outside the completed implementation, they have been identified as areas for future improvement.

Overall, the project achieved its main educational purpose of demonstrating how controlled phishing simulations can support cybersecurity awareness and improve users' ability to recognise suspicious email activities.

# 14. REFERENCES

1. GoPhish. (n.d.). *GoPhish Documentation*. https://docs.getgophish.com/

2. GoPhish. (n.d.). *GoPhish Open-Source Phishing Toolkit*. https://github.com/gophish/gophish

3. Cybersecurity and Infrastructure Security Agency (CISA). (n.d.). *Recognize and Report Phishing*. https://www.cisa.gov/secure-our-world/recognize-and-report-phishing

4. National Institute of Standards and Technology (NIST). (2020). *Trustworthy Email*. Special Publication 800-177 Revision 1. https://csrc.nist.gov/pubs/sp/800/177/r1/final

5. Internet Engineering Task Force (IETF). (2014). *Sender Policy Framework (SPF) for Authorizing Use of Domains in Email*. RFC 7208. https://www.rfc-editor.org/rfc/rfc7208

6. Internet Engineering Task Force (IETF). (2011). *DomainKeys Identified Mail (DKIM) Signatures*. RFC 6376. https://www.rfc-editor.org/rfc/rfc6376

7. Internet Engineering Task Force (IETF). (2015). *Domain-based Message Authentication, Reporting, and Conformance (DMARC)*. RFC 7489. https://www.rfc-editor.org/rfc/rfc7489



**END OF REPORT**
