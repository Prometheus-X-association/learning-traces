# Security Policy

_Last updated: November 2026_

## Reporting a Vulnerability

> **Please do not report security vulnerabilities through public issues, discussions, or pull requests.**

If you believe you've found a vulnerability, please use [GitHub private vulnerability reporting](https://github.com/Prometheus-X-association/learning-traces/security/advisories/new) for coordinated disclosure.

Include as much of the following as possible:

- Type of issue (e.g. credential exposure, insecure transport, injection in xAPI statements)
- Affected version(s) and location of the affected source code (tag/branch/commit or URL)
- Full paths of source files related to the issue (e.g. `PTX_PackageIntegration/Assets/PXRLT/...`)
- Unity version and target platform (Windows, Android/Quest, etc.)
- Step-by-step instructions to reproduce the issue
- Configuration required to reproduce the issue (LRS type, authentication method — **never include real credentials**)
- Impact of the issue, including how an attacker might exploit it
- Proof-of-concept or exploit code (if possible)
- Log files related to the issue (if possible, with credentials and learner personal data redacted)

## Disclosure Policy

We follow a coordinated disclosure model. Please allow us to complete triage and release a fix before any public disclosure.

## Supported Versions

Security fixes are applied to the latest version on the `main` branch and to the `PTX_learningTraces.unitypackage` published in this repository. Older copies of the package are not patched; please update to the latest release.

## Scope

**In scope:**
- Source code in this repository (the `PXRLT` Unity package and the sample project in `PTX_PackageIntegration`)
- The published `PTX_learningTraces.unitypackage`
- How the package handles LRS credentials and sends xAPI statements to the LRS
- Handling of learner personal data (name, email) included in xAPI statements
- Official documentation referencing security-relevant behavior

**Out of scope:**
- Vulnerabilities in third-party dependencies, the Unity engine, or the LRS server itself (please report those upstream)
- Applications built by third parties with this package, unless the issue comes from the package itself
- Issues in forks or unofficial distributions
- Social engineering, phishing, or physical attacks
- Denial-of-service attacks

## Security Considerations for Integrators

- **LRS credentials are embedded in builds.** The username/password or Basic Auth value set in the LRS Configuration asset is stored in the Unity project and compiled into the application, where it can be extracted. Use an LRS account with write-only (statement-posting) permissions dedicated to the application, and never reuse administrator credentials.
- **Do not commit real credentials.** Keep production LRS Configuration assets out of version control, or use placeholder values in the repository.
- **Use HTTPS.** Always point the LRS endpoint to an `https://` URL so that credentials and learner data are encrypted in transit.
- **Personal data.** xAPI statements may contain learner names and email addresses. Make sure your use complies with applicable data-protection rules (e.g. GDPR).

## Acknowledgements

We appreciate responsible disclosure. Reporters who follow this policy will be acknowledged in the release notes of the fix, unless they prefer to remain anonymous.
