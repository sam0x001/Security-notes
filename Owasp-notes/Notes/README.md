# OWASP Security Notes

A curated collection of notes covering common web application vulnerabilities, attack vectors, and security concepts.

## 📚 Table of Contents

| Topic | Description | Link |
| :--- | :--- | :--- |
| **Broken Authentication** | Vulnerabilities in authentication and session management mechanisms. | [View Notes](/Owasp-notes/Notes/broken-authentication.md) |
| **Business Logic** | Flaws in the design and implementation of an application's legitimate processing flows. | [View Notes](/Owasp-notes/Notes/Business-logic.md) |
| **Cache Deception** | Tricking caching mechanisms into storing sensitive, private user data publicly. | [View Notes](/Owasp-notes/Notes/Cache-deception.md) |
| **Cache Poisoning** | Manipulating web caches to serve malicious payloads to other users. | [View Notes](/Owasp-notes/Notes/Cache-poisoning.md) |
| **Command Injection** | Executing arbitrary operating system commands on the host server. | [View Notes](/Owasp-notes/Notes/Command-injection.md) |
| **CSRF (Cross-Site Request Forgery)** | Forcing authenticated users to execute unwanted actions on a web application. | [View Notes](/Owasp-notes/Notes/CSRF.md) |
| **HTTP Parameter Pollution (HPP)** | Manipulating how web applications handle multiple HTTP parameters with the same name. | [View Notes](/Owasp-notes/HTTP-Parameter-Pollution.md) |
| **Open Redirect** | Exploiting unvalidated redirects to forward users to malicious external sites. | [View Notes](/Owasp-notes/open-redirect.md) |
| **Path Traversal** | Accessing files and directories stored outside the web root folder. | [View Notes](/Notes/Path-traversal.md) |

---

## 📂 Repository Structure

```text
OWASP-notes/
├── Notes/
│   ├── Business-logic.md
│   ├── CSRF.md
│   ├── Cache-deception.md
│   ├── Cache-poisoning.md
│   ├── Command-injection.md
│   ├── HTTP-Parameter-Pollution.md
│   ├── Path-traversal.md
│   ├── broken-authentication.md
│   └── open-redirect.md
└── README.md
```