<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0f2027,100:2c5364&text=Maniesh%20Neupane&fontSize=44&fontColor=ffffff&desc=Web%20%26%20API%20security%20%C2%B7%20AWS%20cloud%20security&descSize=16&descAlignY=68" width="100%" alt="Maniesh Neupane banner" />

<p align="center">
  <a href="ADD-APPLE-LINK"><img src="https://img.shields.io/badge/Apple-Security%20Hall%20of%20Fame-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple Security HoF"></a>
  <a href="ADD-GOOGLE-LINK"><img src="https://img.shields.io/badge/Google-VRP%20Hall%20of%20Fame-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google VRP HoF"></a>
  <a href="ADD-MSRC-LINK"><img src="https://img.shields.io/badge/Microsoft-MSRC%20Hall%20of%20Fame-5E5E5E?style=for-the-badge" alt="Microsoft MSRC HoF"></a>
  <a href="https://bugcrowd.com/h/ManieshNeupane18"><img src="https://img.shields.io/badge/Bugcrowd-ManieshNeupane18-F26822?style=for-the-badge" alt="Bugcrowd profile"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Disclosures-90%2B-critical?style=flat-square" alt="90+ disclosures">
  <img src="https://img.shields.io/badge/Programs-30%2B-blue?style=flat-square" alt="30+ programs">
  <img src="https://img.shields.io/badge/Experience-3%2B%20years-success?style=flat-square" alt="3+ years">
  <img src="https://img.shields.io/badge/Open%20to-Remote%20%26%20Freelance-2ea44f?style=flat-square" alt="Open to remote and freelance work">
</p>

# Hey, I'm Maniesh 👋

I break web apps and APIs for a living, and I'm now applying the same mindset to AWS.

For 3+ years I've been an independent security researcher, hunting through Bugcrowd and public programs. I've disclosed **90+ vulnerabilities across 30+ programs** and I'm in the **Apple Security, Google VRP and Microsoft MSRC Halls of Fame**. Most of what I find is what scanners don't catch: broken access control, IDORs and business-logic flaws that only show up when you understand how the app is supposed to work.

I'm based in Kathmandu, Nepal (UTC+5:45), work fully remote, and I'm open to **remote roles and freelance engagements**.

---

## What I do

**Web & API security testing**
Broken access control, IDOR, auth bypass, SSRF, business-logic flaws, GraphQL and REST APIs, Android app analysis. I test manually first and use tools to speed things up, not to replace thinking.

**AWS cloud security (where I'm heading)**
IAM policy auditing and privilege-escalation paths (`iam:PassRole`, `sts:AssumeRole`), CloudTrail analysis, GuardDuty and Security Hub, S3 exposure checks. I map findings to MITRE ATT&CK and NIST CSF so they're useful to defenders, not just attackers.

<p>
  <img src="https://skillicons.dev/icons?i=aws,linux,py,bash,postman,graphql,git" alt="Tools" />
</p>

<sub>Day to day: Burp Suite · ffuf · Nuclei · mitmproxy · JADX · Pacu · ScoutSuite · AWS CLI · Kali</sub>

---

## Work you can look at

### 🧪 AWS Security Lab & IAM Attack Simulator
An interactive lab with an IAM policy simulator, attack simulation, zero-trust demo and network security views. **[Try it live →](https://manieshneupane.com.np/blog/aws-security-lab/)**

<!-- Record a 10-15s GIF of the lab, save it as assets/aws-lab-demo.gif, then delete this line and the closing line below to show it:
<a href="https://manieshneupane.com.np/blog/aws-security-lab/">
  <img src="assets/aws-lab-demo.gif" width="700" alt="AWS Security Lab demo">
</a>
-->

### 🔐 How I think about IAM privilege escalation
A common lab-style escalation path, the kind I look for when auditing IAM:

```mermaid
flowchart LR
  A[Low-priv IAM user] -->|iam:PassRole + lambda:CreateFunction| B[Lambda running an admin role]
  B -->|lambda:InvokeFunction| C[Admin credentials returned]
  C --> D[Account takeover]
```

### 📚 Writeups

| Writeup | What it covers |
|---|---|
| [**IAM Misconfiguration Detection & Remediation**](ADD-LINK) | How risky IAM setups get found and fixed |
| [**GuardDuty + Security Hub Integration**](ADD-LINK) | Wiring detections into one place and alerting on them |
| [**Looker Studio IDOR**](ADD-LINK-ONLY-IF-DISCLOSURE-IS-ALLOWED) | A real access-control bug, from first suspicion to impact |

More at **[manieshneupane.com.np](https://www.manieshneupane.com.np)**.

---

## What I'm working on now

- Expanding the AWS Security Lab with deeper detection logic
- IAM privilege-escalation lab work with Pacu and ScoutSuite
- A Python/boto3 IAM scanner (repo coming)
- Turning more of my bug bounty findings into public writeups

## Background

🎓 BCA, Tribhuvan University (2023–2027)
📜 Google Cybersecurity Professional Certificate · Qualys Vulnerability Management Specialist

---

## Work with me

I'm looking for **remote security roles** (web app pentesting, VAPT, cloud security) and **freelance projects** (web/API penetration tests, access-control reviews, AWS IAM audits).

📩 **manieshneupane@gmail.com**

<p>
  <a href="https://linkedin.com/in/maniesh-neupane-832297260"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/pwn4arn"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.manieshneupane.com.np"><img src="https://img.shields.io/badge/Blog%20%26%20Research-0f2027?style=for-the-badge&logo=vercel&logoColor=white" alt="Blog"></a>
  <a href="ADD-RESUME-LINK"><img src="https://img.shields.io/badge/Resume-PDF-2c5364?style=for-the-badge" alt="Resume"></a>
</p>
