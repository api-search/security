---
certification_count: 1
certifications:
- ISO 27001:2022
description: ''
kind: trust-center
layout: security
name: Vessla Trust Center
name_suffix: Trust Center
overview: Vessla maintains a public trust center documenting ISO 27001:2022 compliance.
provider_name: Vessla
provider_slug: vessla
slug: vessla-trust-center
source_filename: vessla-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://trust.vessla.ai/\nurl: https://trust.vessla.ai/\nhost: trust.vessla.ai\nplatform: vanta\nplatform_evidence: trust.vessla.ai loads its trust report from assets.vanta.com (index-trust-report\n  bundle); the page states \"Vanta checks our controls continuously.\"\ncompany: Kaorad Technology AB (Vessla)\nwebsite: https://vessla.ai\ncontact: security@vessla.ai\nframeworks:\n- name: GDPR\n  source: https://trust.vessla.ai/\n- name: ISO 27001:2022\n  standard_id: iso-27001\n  source: https://trust.vessla.ai/\ncertifications:\n- ISO 27001:2022\nsubprocessors:\n- name: Amazon Web Services\n  purpose: Cloud provider (hosting, databases, storage, backups, logs, Amazon Transcribe,\n    Amazon Bedrock inference)\n  location: European Union (Stockholm eu-north-1; DR and speech-to-text in Ireland\n    eu-west-1)\n- name: Google Workspace\n  purpose: Support e-mail\ncontrol_categories:\n- name: Infrastructure security\n  controls:\
  \ 22\n- name: Organizational security\n  controls: 22\n- name: Product security\n  controls: 6\n- name: Internal security procedures\n  controls: 56\n- name: Data and privacy\n  controls: 8\ndocument_access: Some resources are restricted; request access via the trust center.\nresources: DPA Swedish – Vessla – v1.2 SV (listed on the trust center overview; some\n  resources restricted)\nevidence:\n- url: https://trust.vessla.ai/\n  status: 200\n- url: https://trust.vessla.ai/subprocessors\n  status: 200\n- url: https://vessla.ai/\n  status: 200\nnote: Trust center is a JavaScript-rendered Vanta page, read with a headless browser\n  on 2026-12-24. Subprocessor list above is partial (first entries shown on the overview).\n  Control counts = the three controls shown per category plus the \"View N more\" figure\n  on the overview.\ncompliance_notes:\n  iso_27001: ISO 27001 — Certified by Advantage Partners. Certificate ISMS-VE-110326.\n  gdpr: GDPR — Customer data stored and processed in the\
  \ EU.\n  data_residency: Vessla runs on Amazon Web Services in EU regions, where customer\n    data is stored and processed.\n"
source_yaml_url: https://artifacts.apis.io/vessla/security/vessla-trust-center.yml
summary_line: ISO 27001:2022
tags:
- Property Management
- AI Agents
- Lease Management
trust_url: https://trust.vessla.ai/
---
