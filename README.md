# SPECTRE

Cloud security posture management practice for AWS, Azure, and GCP with compliance mapping.

Part of [Darknode](https://darknode.ai)'s team training.

## Features

SPECTRE is a browser-based cloud security posture management (CSPM) trainer built entirely in vanilla JavaScript. It teaches cloud security auditing, IAM analysis, and compliance assessment through interactive, hands-on scenarios. It never connects to a cloud account: the AWS, Azure and GCP audit results are randomly generated on each run, and the compliance statuses are fixed sample data. The IAM Analyzer and Terraform Scanner do analyze the text you paste.

### 7 Assessment Tabs

- **Posture Dashboard** -- Security score gauge (0-100), risk severity breakdown, 7-point sample trend chart, compliance coverage bars, service breakdown, top 10 critical findings
- **AWS Audit** -- 50 security checks across S3, IAM, EC2, RDS, CloudTrail, Lambda, VPC, and KMS with service filtering and severity/status dropdowns
- **Azure Audit** -- 40 checks across NSG, Storage, Key Vault, Azure AD, VM, App Service, and SQL
- **GCP Audit** -- 35 checks across Compute, IAM, Cloud Storage, VPC, Cloud SQL, KMS, and Logging
- **IAM Analyzer** -- Parse JSON IAM policies, detect overprivileged permissions, wildcard actions, privilege escalation paths, and build a visual permission matrix
- **Compliance** -- Sample status for 5 frameworks: CIS Benchmarks (25 controls), NIST 800-53 (20 controls), SOC 2 (15 controls), PCI-DSS v4.0 (12 controls), HIPAA (10 controls) with gap analysis
- **Terraform Scanner** -- 15 regex-based HCL security checks with a sample config that triggers 15 findings, line-level findings with fix recommendations

### Key Capabilities

- 125 security checks with CIS Benchmark IDs across 3 cloud providers
- Sample AWS, Azure, and GCP JSON configurations for demo and practice
- IAM policy parser with privilege escalation detection and permission matrix grid
- 5 compliance frameworks with pass/fail per control and exportable gap analysis
- Terraform HCL line scanner with line-level findings and remediation guidance
- SVG security score gauge with animated fill
- Inline CSS that follows the host page's theme variables
- ES module with `renderSpectre(container)` and `cleanupSpectre()` exports
- Zero external dependencies

## Usage

SPECTRE is designed to run inside the Darknode web platform. It can also be imported as a standalone ES module:

```js
import { renderSpectre, cleanupSpectre } from './spectre.js';
renderSpectre(document.getElementById('app'));
```

## License

MIT -- see [LICENSE](LICENSE) for details.

---

Built by [Darknode](https://darknode.ai)
