# DISCLAIMER
The extension is delivered as-is and is published under **GNU LGPL v3** open source license.

# 1. Description

This Extension is a **Universal Analyzer** that extends CAST AIP technology coverage for **Terraform** infrastructure-as-code files (`.tf`, `.TF`).

It parses Terraform configuration files, creates a rich object model of all infrastructure declarations, resolves dependencies between blocks, and runs **25 static quality and security rules** derived from tfsec, Checkov, CIS Benchmarks, OWASP, and HashiCorp's official best-practice documentation.

Extension GitHub repository: https://github.com/CAST-Extend/com.castsoftware.uc.terraform

## 1.1 Version

| Version | Date | Key Notes |
|:-------:|:----:|-----------|
| 1.0.0-funcrel | 01/07/2026 | First functional release: architecture parser, 25 quality/security rules, dependency detection |
| 1.0.1 | 07/09/2026 | Package information review |
| 1.0.2 | 17/07/2026 | Corrected wrong object IDs (out of range) |
| 1.0.3 | 23/07/2026 | Exception management debug |
| 1.0.4 | 01/10/2026 | Installation debug |


## 1.2 Use Cases

**Extension of technology coverage (Universal Analyzer):**
- Technology: Terraform (HashiCorp Configuration Language — HCL)
- File extensions analyzed: `*.tf`, `*.TF`

**Extension of quality rules:**
- 25 rules covering **Security**, **Quality**, and **Reliability** categories
- Aligned with CIS AWS Benchmarks, OWASP Top 10, NIST SP 800-52r2, PCI-DSS, HIPAA

**Extension of artifacts:**
- 10 new object types covering all major Terraform block kinds (resource, module, variable, data, provider, output, locals, …)

---

# 2. Compatibility

## 2.1 CAST AIP Compatibility

| CAST AIP Release | Supported | Extension Version |
|:----------------:|:---------:|:-----------------:|
| 8.3.x and above  | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 1.0.0-funcrel |
| 8.1.x – 8.2.x    | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 1.0.0-funcrel |
| Below 8.1.x      | Not tested | — |

Minimum declared dependency: **CAIP 8.1.0**.

## 2.2 Other Technology Compatibility

No external runtime dependency (pure Python implementation — no third-party parser required).

---

# 3. Prerequisites & Installation

## 3.1 Prerequisites

- An installation of any compatible release of CAST AIP (see table above)
- Python 3.x available in the CAST analysis environment (provided by CAST AIP)
- Source code delivered as `.tf` / `.TF` files, encoded in **UTF-8**

> **WARNING:** All Terraform files must be encoded in UTF-8; otherwise the extension may fail to parse them correctly.

## 3.2 Installation Instructions

- Download the extension from the CAST Extension Downloader, or select it directly in AIPConsole
- Install using CAST Server Manager or AIPConsole:

**Installing with new CAST Schemas in Server Manager:**
1. Launch CAST Server Manager and connect to the CAST Storage Service or RDBMS
2. Click **Schema Installation** or **Database Installation** on the toolbar
3. Select the appropriate platform installation option and click **Next**
4. Choose the extension version in the **Version** drop-down and confirm
5. Click **Proceed** — the extension is installed together with the CAST schemas

**Installing with existing CAST Schemas in Server Manager:**
1. Launch CAST Server Manager and connect to the existing schemas
2. Right-click the target schema group and select **Manage Extensions**
3. Choose the extension version and click **Proceed**

---

# 4. How to Use

## 4.1 Features and Environment

- Use this extension whenever your application contains **Terraform infrastructure-as-code** files (`.tf`)
- The extension detects all infrastructure blocks, their attributes, and the references between them
- After analysis, all Terraform objects and their call/use dependencies are visible in CAST Enlighten
- Quality and security violations are reported directly on the affected blocks

## 4.2 Analysis Strategy

Nothing specific beyond standard CAST AIP analysis workflow.

## 4.3 Extension of Technology Coverage (Universal Analyzer)

### Packaging and Delivering Source Code

Provide the **complete Terraform project directory** (one or more `.tf` files).  
Standard Terraform project layouts are supported, including:

| Source Type | Required Extension |
|-------------|-------------------|
| Terraform configuration files | `*.tf` |
| Terraform configuration files (uppercase) | `*.TF` |

No additional file types are required. Variable definition files (`.tfvars`) are not parsed by the extension.

### Configure the Analysis Unit

1. In AIPConsole or CAST Management Studio, define a **Universal Analyzer** analysis unit
2. Point it to the directory containing the `.tf` files
3. Select the **TERRAFORM** language
4. Run the standard analysis

### Analyzing Source Code

Proceed as with any standard CAST AIP analysis. No special configuration is required beyond pointing the analysis unit to the correct source directory.

## 4.4 Documentation History

| Date | Version | Notes |
|------|---------|-------|
| 01/07/2026 | 1.0.0 | First release |
| 09/09/2026 | 1.0.1 | Package information review |

---

# 5. What Results Can Be Expected

Once the analysis/snapshot generation has completed, the following objects and links will be available in CAST Enlighten.

## 5.1 Outputs — Object Types

The extension creates one object per Terraform block, using the types listed below:

| Terraform Block | CAST Object Type | Hierarchy Level |
|-----------------|-----------------|:---------------:|
| `terraform {}` | TERRAFORMMain | 1 |
| `provider {}` | TERRAFORMProvider | 1 |
| `variable {}` | TERRAFORMVariable | 1 |
| `locals {}` | TERRAFORMLocals | 1 |
| `local` (individual entry) | TERRAFORMLocal | 2 |
| `data {}` | TERRAFORMData | 1 |
| `resource {}` | TERRAFORMResource | 1 |
| `module {}` | TERRAFORMModule | 1 |
| `output {}` | TERRAFORMOutput | 1 |
| Generic/unknown block | TERRAFORMGenericBlock | 1 |

## 5.2 Links

The extension detects and creates **call/use links** between Terraform objects based on expression references found inside block bodies:

| Reference Pattern | Example | Resolved To |
|-------------------|---------|-------------|
| `var.<name>` | `var.region` | TERRAFORMVariable object |
| `local.<name>` | `local.common_tags` | TERRAFORMLocal object |
| `module.<name>` | `module.vpc` | TERRAFORMModule object |
| `data.<type>.<name>` | `data.aws_ami.ubuntu` | TERRAFORMData object |
| `<resource_type>.<name>` | `aws_instance.web` | TERRAFORMResource object |

## 5.3 Quality Rules

The extension implements **25 static analysis rules** across three categories.

Each rule is identified by its **CAST internal metric ID** (the numeric ID registered in the AIP platform and visible in Enlighten). The **Code** column shows the short parser identifier used internally; the **TC** column lists the CAST Technical Criteria the rule rolls up into; the **ISO 5055 TC** column lists the CWE-based Technical Criteria that contribute to the ISO/IEC 5055 quality measure (empty when the rule does not participate in ISO 5055 scoring).

### 5.3.1 Security Rules (12 rules)

| CAST ID | Code | Name | Severity | TC | ISO 5055 TC | Description |
|---------|------|------|:--------:|----|:-----------:|-------------|
| 2586464 | TF-Q007 | HardcodedCredentials | HIGH | 66064, 66066 | 1061093, 1061036 | Sensitive attribute (password, secret, key, token, credential) contains a literal string instead of a variable or secrets-manager reference |
| 2586470 | TF-Q010 | S3BucketWithPublicACL | HIGH | 66064, 66063 | 1061082 | S3 bucket ACL is set to `public-read` or `public-read-write`, exposing bucket contents to the public internet |
| 2586474 | TF-Q012 | EncryptionExplicitlyDisabled | HIGH | 66064 | — | Storage or database resource has `encrypted = false` |
| 2586476 | TF-Q013 | IngressOpenToAllIPs | HIGH | 66064, 66063 | 1061082 | Security-group rule allows inbound traffic from `0.0.0.0/0` or `::/0` (CIS AWS Benchmark 4.1) |
| 2586478 | TF-Q014 | RDSInstancePubliclyAccessible | HIGH | 66064, 66063 | 1061082 | RDS instance has `publicly_accessible = true` (CIS AWS Benchmark 2.3.2) |
| 2586490 | TF-Q020 | OverlyPermissiveIAMPolicy | HIGH | 66064, 66063 | 1061082 | IAM policy contains `*` for actions or resources (OWASP A01, CIS AWS 1.16) |
| 2586492 | TF-Q021 | DeprecatedTLSVersion | HIGH | 66064 | — | Resource references TLSv1.0 or TLSv1.1 (NIST SP 800-52r2) |
| 2586494 | TF-Q022 | SSHPortOpenToInternet | HIGH | 66064, 66063 | 1061082 | Security group allows port 22 (SSH) from `0.0.0.0/0` (CIS AWS Benchmark 4.1) |
| 2586496 | TF-Q023 | RDPPortOpenToInternet | HIGH | 66064, 66063 | 1061082 | Security group allows port 3389 (RDP) from `0.0.0.0/0` (CIS AWS Benchmark 4.2) |
| 2586486 | TF-Q018 | SensitiveVariableNotMarkedSensitive | MEDIUM | 66064, 66066 | — | Variable with sensitive name does not set `sensitive = true` |
| 2586498 | TF-Q024 | HTTPListenerWithoutHTTPSRedirect | MEDIUM | 66064 | — | Load-balancer listener on port 80 without HTTPS redirect (OWASP A02) |
| 2586500 | TF-Q025 | MissingLoggingConfiguration | MEDIUM | 66064 | 1061087 | S3 bucket or CloudTrail resource lacks a `logging` block (CIS AWS 3.x) |

### 5.3.2 Quality Rules (9 rules)

| CAST ID | Code | Name | Severity | TC | ISO 5055 TC | Description |
|---------|------|------|:--------:|----|:-----------:|-------------|
| 2586452 | TF-Q001 | MissingRequiredVersionConstraint | MEDIUM | 61004, 61016 | — | `terraform {}` block does not specify `required_version` |
| 2586454 | TF-Q002 | MissingProviderVersionConstraint | MEDIUM | 61004, 61016 | — | Provider entry in `required_providers` lacks a version constraint |
| 2586468 | TF-Q009 | HardcodedAMIID | MEDIUM | 61004, 66069 | 1061114 | AMI ID literal (`ami-xxxxxxxx`) used directly instead of a `data` source |
| 2586482 | TF-Q016 | MissingRemoteBackendConfiguration | MEDIUM | 61016 | — | `terraform {}` block does not configure a remote backend |
| 2586456 | TF-Q003 | VariableMissingTypeConstraint | LOW | 66062, 61024 | — | `variable {}` block has no `type` attribute |
| 2586458 | TF-Q004 | VariableMissingDescription | LOW | 61008, 61006 | — | `variable {}` block has no `description` attribute |
| 2586460 | TF-Q005 | OutputMissingDescription | LOW | 61008, 61006 | — | `output {}` block has no `description` attribute |
| 2586462 | TF-Q006 | ResourceMissingTags | LOW | 61004, 61016 | — | `resource {}` block defines no `tags` attribute |
| 2586466 | TF-Q008 | HardcodedCloudRegion | LOW | 61004, 66069 | 1061114 | Cloud region literal hardcoded instead of parameterized via a variable |

### 5.3.3 Reliability Rules (4 rules)

| CAST ID | Code | Name | Severity | TC | ISO 5055 TC | Description |
|---------|------|------|:--------:|----|:-----------:|-------------|
| 2586472 | TF-Q011 | S3BucketVersioningNotEnabled | MEDIUM | 61004, 66069 | — | `aws_s3_bucket` does not explicitly enable versioning (CIS AWS Benchmark 2.1.3) |
| 2586480 | TF-Q015 | DeletionProtectionDisabled | MEDIUM | 66069 | — | Critical resource has `deletion_protection = false` |
| 2586484 | TF-Q017 | ForceDestroyEnabled | MEDIUM | 66069 | — | Resource has `force_destroy = true` |
| 2586488 | TF-Q019 | MissingPrevent_destroyLifecycle | MEDIUM | 66069 | — | Critical resource lacks `lifecycle { prevent_destroy = true }` |

### 5.3.4 Technical Criteria Reference

Standard CAST AIP Technical Criteria referenced by the rules above:

| TC ID | Name | CAST Quality Characteristic |
|-------|------|---------|
| 61004 | Avoid Tricky Code | Robustness / Maintainability |
| 61006 | Architecture and Design | Maintainability |
| 61008 | Documentation | Maintainability |
| 61016 | Programming Practices | Reliability / Maintainability |
| 61024 | Exception Handling | Reliability |
| 66062 | Programming Practices (Maintainability) | Maintainability |
| 66063 | Input Validation Management | Security |
| 66064 | Secure Coding - Input Validation | Security |
| 66066 | Secure Coding - Data Leakage | Security |
| 66069 | Architecture - Error and Exception Handling | Reliability |

### 5.3.5 ISO 5055 Mapping

Rules that contribute to ISO/IEC 5055 quality measures. Rules with no ISO 5055 TC mapping are excluded from this table.

| CAST ID | Code | Name | ISO 5055 TC |
|---------|------|------|:-----------:|
| 2586464 | TF-Q007 | HardcodedCredentials | 1061093, 1061036 |
| 2586466 | TF-Q008 | HardcodedCloudRegion | 1061114 |
| 2586468 | TF-Q009 | HardcodedAMIID | 1061114 |
| 2586470 | TF-Q010 | S3BucketWithPublicACL | 1061082 |
| 2586476 | TF-Q013 | IngressOpenToAllIPs | 1061082 |
| 2586478 | TF-Q014 | RDSInstancePubliclyAccessible | 1061082 |
| 2586490 | TF-Q020 | OverlyPermissiveIAMPolicy | 1061082 |
| 2586494 | TF-Q022 | SSHPortOpenToInternet | 1061082 |
| 2586496 | TF-Q023 | RDPPortOpenToInternet | 1061082 |
| 2586500 | TF-Q025 | MissingLoggingConfiguration | 1061087 |

---

# 6. Known Limitations

- Variable definition files (`.tfvars`) are not analyzed
- Dynamic expressions using `for`, `for_each`, or `count` are parsed for violations but dependency links may be incomplete for complex interpolations
- Multi-file module references (cross-directory) are resolved within the same analysis unit only

---

# 7. Components Present in the Package

Analysis is accomplished through a combination of language definition files and a Python implementation:

**Language definition files:**
- `Configuration/Languages/TERRAFORM/TERRAFORMMetaModel.xml` — object type and metric property declarations (metamodel file_no = 586)
- `Configuration/Languages/TERRAFORM/TERRAFORMCastMetrics.xml` — CAST metrics configuration

**Python source files:**
- `application_extension.py` — CAST `ApplicationLevelExtension` entry point; orchestrates the full analysis at application level
- `terraform_ArchitectureParser.py` — HCL block parser; extracts objects and resolves inter-block references (dependencies)
- `terraform_QualityChecker.py` — Static quality and security checker; implements all 25 rules
- `language_parser.py` — Wrapper bridging the architecture parser to the CAST framework
- `language_quality_checker.py` — Wrapper bridging the quality checker to the CAST metric framework
- `content_enrichment.py` — Post-analysis enrichment operations
- `parser_wrapper.py` — Generic parser orchestration wrapper
- `utility.py` — Shared utility library (logging, CSV I/O, file walking, temp folder management)
- `cast_upgrade_1_6_25.py` — CAST SDK compatibility shim

**Data files:**
- `artifacts.csv` — Maps Terraform block keywords to CAST object type names and hierarchy levels
- `metrics.csv` — Defines the 25 quality rules with parser code, name, category, severity, description, and CAST internal metric ID (the numeric ID registered in the AIP platform)

**Install scripts:**
- `InstallScripts/CastStorageService/DIAG/` — SQL install/uninstall scripts for diagnostics schemas
- `InstallScripts/Common/ADG/` — ADG additional metrics XML and PCK scripts
- `InstallScripts/Common/DIAG/` — DIAG PCK scripts

---

# 8. References

- HashiCorp Terraform documentation: https://developer.hashicorp.com/terraform
- CIS AWS Foundations Benchmark: https://www.cisecurity.org/benchmark/amazon_web_services
- OWASP Top 10: https://owasp.org/Top10
- NIST SP 800-52r2: https://csrc.nist.gov/publications/detail/sp/800-52/rev-2/final
- tfsec: https://aquasecurity.github.io/tfsec
- Checkov: https://www.checkov.io

---

# 9. Version of Documentation Used

Version 1.0 of "TERRAFORM Extension Wiki" — based on Template Wiki v2.1.
