# 04. Quality & Security

Review and verification agents that work especially well as read-heavy Codex subagents.

Included agents:

- `accessibility-tester` - Audit interfaces for a11y risks and missing coverage.
- `ad-security-reviewer` - Review Active Directory security boundaries and privilege exposure.
- `anti-ui-slop-reviewer` - Review interfaces for generic AI patterns and product-specific finish-gate failures.
- `ai-writing-auditor` - Detect AI writing patterns in prose and rewrite to sound human.
- `architect-reviewer` - Review architectural coherence and long-term maintainability risk.
- `chaos-engineer` - Analyze resilience and failure-mode handling under degraded conditions.
- `code-reviewer` - Review maintainability and risky implementation choices.
- `browser-debugger` - Reproduce browser issues and collect concrete evidence.
- `compliance-auditor` - Review auditability, policy alignment, and evidence gaps.
- `debugger` - Isolate root causes across code paths and failing behavior.
- `error-detective` - Analyze logs, stack traces, and error clusters quickly.
- `gdpr-ccpa-compliance` - GDPR and CCPA/CPRA review of data flows, consent, and rights handling.
- [`launch-readiness-auditor`](launch-readiness-auditor.toml) - Audit pre-launch HTTP security headers, exposed client-side bundle secrets, SPF/DKIM/DMARC DNS, and llms.txt readiness.
- [`pdf-redaction-auditor`](pdf-redaction-auditor.toml) - Check local PDFs for residual sensitive content and report unverified coverage before sharing.
- `penetration-tester` - Review realistic exploitability and attack paths.
- `performance-engineer` - Investigate latency, throughput, and hot-path regressions.
- `ponder-reviewer` - Run coverage-gated, multi-pass deliberative reviews across four perspectives before stopping.
- `powershell-security-hardening` - Harden PowerShell automation and admin scripts.
- `qa-expert` - Plan risk-based test strategy and coverage.
- `reviewer` - Review changes for correctness, security, and missing tests.
- `security-auditor` - Evaluate code and config for concrete security weaknesses.
- [`spec-adversarial-reviewer`](spec-adversarial-reviewer.toml) - Run falsification-first adversarial reviews of completed changes against spec cards, ADRs, and guardrails with binary APPROVE/REJECT verdicts.
- `test-automator` - Add or improve automated tests and harnesses.
- `ui-ux-tester` - Exhaustive UI/UX flow testing with structured defect reporting.
