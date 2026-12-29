# Security Policy

**Repository:** `shajeduzzamanenan992008inc/shajeduzzamanenan992008inc`  
**Profile Owner:** Shajeduzzaman Enan  
**Policy Version:** 1.0  
**Last Updated:** December 28, 2026

## 1. Purpose

The security of this GitHub profile repository matters. This policy explains how to report a suspected vulnerability or security exposure responsibly.

This repository is primarily a personal GitHub profile page built from Markdown, SVG assets, and GitHub Actions configuration. It is not, by itself, a hosted application, authentication service, API platform, or production server. The policy is therefore intentionally limited to systems and materials within the repository owner's authority.

## 2. Scope

### In scope

Security reports may concern:

- This repository's contents, including `README.md`, original SVG assets, and repository configuration.
- GitHub Actions workflow files maintained in this repository, including `.github/workflows/codeql.yml`.
- Accidental publication of credentials, access tokens, private keys, personal data, or other sensitive information by the repository owner.
- A demonstrable issue in repository-controlled content or configuration that could cause a security impact to the repository, its maintainers, or visitors.
- A compromised or malicious change to repository-controlled files or workflow configuration.

### Out of scope

Unless the repository owner separately confirms authorization, the following are not in scope:

- GitHub.com, GitHub accounts, GitHub infrastructure, or GitHub's own services.
- Third-party badge, statistics, typing-animation, image-hosting, font, analytics, or other external services embedded or linked by the profile.
- Other repositories linked from the profile, unless their respective owners have authorized testing.
- Hosting providers, domain registrars, networks, devices, or systems not owned or administered by the repository owner.
- Testing another person's account, data, repository, infrastructure, or credentials.

A third-party service being referenced by the profile does not make that service part of this repository's authorized security-testing scope.

## 3. How to Report a Vulnerability

**Please do not publish vulnerability details, credentials, tokens, private information, or exploit steps in a public GitHub Issue, Discussion, Pull Request, or commit.**

Preferred reporting method:

1. Open this repository's **Security** tab.
2. Use **Report a vulnerability** / GitHub Private Vulnerability Reporting, if that feature is enabled.
3. Provide a concise description, affected file or workflow, security impact, and safe reproduction information.

If private vulnerability reporting is unavailable, contact the owner through the contact route on the GitHub profile:

https://github.com/shajeduzzamanenan992008inc

Do not send secrets or sensitive proof-of-concept material through a public issue or public comment. If a report concerns GitHub itself or another third-party service, report it through that provider's own security process.

## 4. What to Include

A useful report should include, where possible:

- A clear summary of the suspected issue.
- The affected repository path, file, workflow, or commit.
- The potential security impact and the conditions required to trigger it.
- Minimal, non-destructive reproduction steps.
- Relevant timestamps and sanitized screenshots or logs.
- A safe suggested mitigation, if known.

Please redact credentials, personal data, private URLs, and any information that is not necessary to demonstrate the issue.

## 5. Responsible Testing Requirements

Security research must be performed in good faith and only within systems and assets that the researcher is authorized to test.

Researchers must not:

- Access, modify, delete, or disclose another person's data.
- Attempt to obtain passwords, tokens, private keys, or other credentials.
- Test or exploit GitHub, hosting providers, or third-party services through this repository's profile links.
- Perform denial-of-service, resource exhaustion, spam, phishing, social-engineering, or destructive testing.
- Bypass authentication or access controls on systems outside the researcher's authority.
- Persist access, install malware, alter repository history, or interfere with repository availability.
- Publicly disclose an unremediated vulnerability or sensitive details before coordinating with the owner, except where disclosure is required by law.

Stop testing immediately if you encounter personal data, credentials, private information, or access to a system outside the intended scope. Do not download, retain, or share such information; include only the minimum details needed to report the exposure.

## 6. Coordinated Disclosure

Please allow the repository owner a reasonable opportunity to assess and address a valid report before public disclosure.

The owner will make reasonable efforts to acknowledge and investigate reports, but this personal repository does not promise a fixed response time, bounty, financial reward, or guaranteed remediation timeline.

The researcher and owner may coordinate an appropriate disclosure date after the issue has been understood and mitigated. Do not assume a report has been accepted until the owner confirms receipt.

## 7. Researcher Safe-Harbor Commitment

Where permitted by applicable law, the repository owner does not intend to pursue or support legal action against a researcher solely for security research that:

- is conducted in good faith;
- is limited to the in-scope materials;
- follows this policy;
- avoids privacy violations, disruption, data exfiltration, and destructive activity; and
- is promptly and responsibly reported.

This statement is not authorization to access systems outside scope, does not override third-party terms or applicable law, and does not provide immunity for conduct beyond this policy.

## 8. Repository Security Practices and Limitations

The repository may use GitHub-provided security features and automated analysis. Such features do not guarantee that every vulnerability, malicious change, exposed secret, dependency issue, or third-party service problem will be detected.

The CodeQL workflow, where enabled and successfully executed, is one security signal only. It is not a security certification or a guarantee that the profile, GitHub, or external services are secure.

The owner should avoid committing secrets and should rotate any credential that is accidentally exposed. A public profile repository should contain only information and assets intended for public viewing.

## 9. Policy Changes

This policy may be updated as the repository, its workflows, or its security practices change. The version in the default branch is the current published policy.

---

**Thank you for helping keep this repository and its visitors safe.**
