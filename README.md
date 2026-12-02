# Charlotte Cuff

**Cyber Security Graduate · BSc Mathematics & Computer Science (2:1), Nottingham Trent University**

I'm looking for **entry-level SOC analyst and GRC roles**. My interest in security started during my dissertation, where I built a health app that had to protect sensitive patient data under UK GDPR. Since then I've been reviewing my own code for vulnerabilities and building security tooling of my own.

**Portfolio:** [charlottecuff.github.io](https://charlottecuff.github.io) · **LinkedIn:** [charlotte-a-cuff](https://www.linkedin.com/in/charlotte-a-cuff)

---

## What I bring

- **Data protection and compliance:** designed an app around UK GDPR, with privacy by design, encryption at rest and access controls (useful for GRC).
- **Finding weaknesses in code:** each project README below includes a *Security notes* section where I review my own code and identify issues such as command injection, SQL injection, plaintext password storage and hardcoded credentials, along with how to fix them.
- **Analytical background:** a mathematics degree means I'm comfortable with data, logs and evidence-based reasoning (useful for SOC triage and risk assessment).
- **Systems knowledge:** Docker, Linux, networking with sockets and HTTP, MySQL/SQLite, and message queues (RabbitMQ).

---

## Currently building

**Cloud Misconfiguration Detector:** a small Cloud Security Posture Management tool for AWS. I deploy deliberately misconfigured resources with Terraform (a public S3 bucket, an over-permissive IAM policy, unencrypted storage, an open security group), scan them with **Checkov**, and write my own Python scanner to flag the same issues independently.

`Terraform` `AWS` `IAM` `Checkov` `Python`

---

## Projects

| Project | What it is | Security highlights |
|---|---|---|
| [**medmonitor-intelligence**](https://github.com/charlottecuff/medmonitor-intelligence) ([overview](https://charlottecuff.github.io/medmonitor.html)) | Dissertation: iOS app for cardiovascular risk prediction using on-device ML (LightGBM via Core ML) with SHAP explanations | Encrypted health data at rest, CryptoKit credential hashing, biometric authentication, session timeouts, UK GDPR alignment |
| [**cyclenest-rest-api**](https://github.com/charlottecuff/cyclenest-rest-api) | Java REST API with MongoDB Atlas, RabbitMQ, OSRM routing and Docker, load-tested with JMeter | Found a hardcoded database password in my own Git history: rotated it, purged it from every commit and moved it to an environment variable |
| [**distributed-file-storage-load-balancer**](https://github.com/charlottecuff/distributed-file-storage-load-balancer) | Java/JavaFX simulated cloud file store running on Docker Compose (MySQL and 4 storage containers) with a queue-based traffic scheduler | Salted PBKDF2 password hashing, role-based access; self-review found a command-injection risk and a shared salt |
| [**wework-ios**](https://github.com/charlottecuff/wework-ios) | iOS workforce app: geofenced QR clock-in, Face ID-protected payslips, rotas and Core ML demand forecasting | Found Firestore rules that anonymous sign-in could bypass; locked the database and verified the fix |
| [**cpp-timetable-scheduling-app**](https://github.com/charlottecuff/cpp-timetable-scheduling-app) | C++ console timetabling system with admin and student roles, backed by MySQL | Parameterised queries, role checks; self-review found plaintext passwords and SQL injection via dynamic table names |
| [**flight-checker-python**](https://github.com/charlottecuff/flight-checker-python) | Python app that loads, searches and analyses flight data from CSV files | Data handling and input processing |
| [**PokerNEA**](https://github.com/charlottecuff/PokerNEA) | My first project, built at 17: multiplayer Texas Hold'em in C# with WPF, a TCP client–server and SQL Server accounts | Parameterised SQL queries; README reflects on plaintext passwords and unencrypted traffic |

---

## Skills

**Security:** secure software development · data protection & UK GDPR · password hashing & cryptography fundamentals · code review for common vulnerabilities (OWASP-style issues) · cloud misconfiguration detection

**Languages:** Python · Java · C / C++ · C# · SQL · Bash · Swift · JavaScript · R

**Tools & platforms:** Linux · Docker & Docker Compose · Git · AWS · Terraform · Checkov · MySQL · SQLite · RabbitMQ

**Also covered in my degree:** socket programming, HTTP clients and REST services, JSON (Jackson), message queues, machine learning

---

## Get in touch

I'm happy to talk about entry-level SOC or GRC opportunities. The best way to reach me is via [LinkedIn](https://www.linkedin.com/in/charlotte-a-cuff) or my [portfolio](https://charlottecuff.github.io).
