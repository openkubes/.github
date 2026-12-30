# OpenKubes security disclosure policy

## Report privately

Please keep suspected vulnerabilities confidential. Do not post sensitive details in public issues, pull requests, discussions, Slack or other public channels.

For a single affected repository, prefer GitHub private vulnerability reporting where available. Sign in, open the affected repository and go to **Security and quality → Advisories → Report a vulnerability**. Confirm the repository name before submitting the private form. Availability varies by repository.

Kubernauts provides a dedicated OpenKubes security reporting address, **security@kubernauts.de**. Use it if GitHub is unavailable to you, the reporting option is missing, several repositories are affected or a response is overdue. Keep vulnerability reports out of the general support channel. Leave sensitive details out of the subject line. For follow-ups, include the existing private reference if available. No public issue is needed.

Include the component, release or commit, relevant environment, observed behavior, likely impact and minimal safe steps to understand the issue. Flag suspected active exploitation. Omit credentials, keys, kubeconfigs, personal data and raw production logs. Do not access systems or data without authorization.

## Scope and versions

This policy covers OpenKubes-maintained code, documentation and distribution changes where this policy is displayed. A repository’s own security policy takes precedence. For issues solely in upstream software, use the upstream project’s verified private disclosure process. If ownership is unclear, use the fallback above.

Consult the component’s published support information for maintained versions. If uncertain, report the exact version privately. Receipt does not guarantee a fix or backport.

## Response and coordination

The Security Owner coordinates confidential intake, triage and response. The Security Deputy monitors notifications, covers absences and escalates concerns to the Owner. We escalate suspected active exploitation immediately upon discovery.

We aim to acknowledge receipt within three business days and provide initial triage or a status update within seven business days of receipt. These are operational targets, not contractual guarantees. Remediation is risk-based.

Authorized component maintainers investigate and prepare fixes. Independent verification and human authorization govern releases and advisory publication. Please coordinate disclosure privately with us while we assess affected versions, mitigations and timing. Discuss credit preferences privately before publication.
