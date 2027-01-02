---
certification_count: 4
certifications:
- HIPAA
- SOC 2 Type I
- SOC 2 Type II
- GDPR
description: ''
kind: trust-center
layout: security
name: Parameter Trust Center
name_suffix: Trust Center
overview: Parameter maintains a public trust center documenting HIPAA, SOC 2 Type I, SOC 2 Type II, and GDPR compliance.
provider_name: Parameter
provider_slug: parameter
slug: parameter-trust-center
source_filename: parameter-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nprobe: true\nsource: https://trust.parameter.ai/\nurl: https://trust.parameter.ai/\nhost: trust.parameter.ai\ncompany: Parameter\nwebsite: https://www.parameter.ai/\ncontact: security@parameter.ai\noverview: Parameter is an AI-powered security platform that continuously finds and validates vulnerabilities before attackers\n  can exploit them. Formerly known as Hex Security.\ncertifications:\n- HIPAA\n- SOC 2 Type I\n- SOC 2 Type II\n- GDPR\ncertifications_previously_read:\n- ISO 27001\n- PCI DSS\n- FedRAMP\ncompliance_notes:\n  not_held:\n  - ISO 27001\n  - PCI DSS\n  - FedRAMP\n  note: The earlier keyword probe of https://www.parameter.ai/security also matched ISO 27001, PCI DSS and FedRAMP; on parameter.ai\n    those names refer to penetration-testing services Parameter sells for customers' audits (/compliance/iso-27001-penetration-testing,\n    /compliance/pci-pentest, /compliance/fedramp-penetration-testing), not certifications\
  \ Parameter holds. The trust center's\n    Compliance section lists only HIPAA, SOC 2 Type I, SOC 2 Type II and GDPR.\nresources: SOC 2 Type 1 - Report; SOC 2 Type II - Report; SOC 2 Type II - Letter of Engagement (all behind Request access)\ndocument_access: gated (Request access)\ncontrol_categories:\n- name: Infrastructure security\n  controls: 17\n- name: Organizational security\n  controls: 7\n- name: Product security\n  controls: 5\n- name: Internal security procedures\n  controls: 30\n- name: Data and privacy\n  controls: 3\nsubprocessors:\n- name: Google Cloud Platform\n  purpose: Cloud provider\n- name: Google Workspace\n  purpose: Identity provider\n- name: OpenAI\n  purpose: Engineering\n- name: Anthropic\n  purpose: Engineering\n- name: Fireworks.ai, Inc.\n  purpose: Engineering\nsubprocessor_count: 5\nevidence:\n- source: https://trust.parameter.ai/\n  kind: rendered trust center page (HTTP 200)\n- source: https://trust.parameter.ai/subprocessors\n  kind: rendered subprocessor\
  \ table (HTTP 200)\n- source: https://www.parameter.ai/security\n  keywords:\n  - soc 2\n  - soc2\n  - iso 27001\n  - pci dss\n  - hipaa\n  - fedramp\n  - trust center\n  - gdpr\n"
source_yaml_url: https://artifacts.apis.io/parameter/security/parameter-trust-center.yml
summary_line: HIPAA, SOC 2 Type I, SOC 2 Type II, GDPR
tags:
- Pentesting
- Cloud Security
- Attack Surface Management
- Vulnerability Scanning
- API Security
- Web Application Security
- Red team as a service
- Supply Chain Security
- MCP
- Security
trust_url: https://trust.parameter.ai/
---
