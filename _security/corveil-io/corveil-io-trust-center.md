---
api_specs:
- filename: corveil-io-clients-openapi-generated.yml
  format: yaml
  label: Corveil AI Gateway
  slug: corveil-ai-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-clients-openapi-generated.yml
- filename: corveil-io-core-openapi-generated.yml
  format: yaml
  label: Corveil Webhooks
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-core-openapi-generated.yml
- filename: corveil-io-sensors-openapi-generated.yml
  format: yaml
  label: Corveil Sensors API
  slug: sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-sensors-openapi-generated.yml
certification_count: 0
certifications: []
description: ''
kind: trust-center
layout: security
name: Corveil Trust Center
name_suffix: Trust Center
overview: Corveil maintains a public trust center covering its security and compliance posture.
provider_name: Corveil
provider_slug: corveil-io
slug: corveil-io-trust-center
source_filename: corveil-io-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://corveil.com/trust\nurl: https://corveil.com/trust\ncompany: Corveil\nwebsite: https://corveil.com/\ncontact: security@corveil.com\ncertifications: []\nnote: The trust center lists no completed certification. SOC 2 Type I is \"In Progress\" (\"Readiness work for a SOC 2 Type I audit is underway. We will publish a report date once an auditor is engaged.\"), SOC 2 Type II and an independent penetration test are \"Planned\". The probe's keyword hit on \"SOC 2\" was a status row, not an attestation, so it is not recorded as a certification.\nframeworks:\n- name: SOC 2 Type I\n  status: in-progress\n- name: SOC 2 Type II\n  status: planned\n- name: Penetration Testing\n  status: planned\n- name: NIST AI RMF 1.0\n  status: framework-mapping\n  url: https://corveil.com/trust/ai-rmf\n  note: Voluntary guidance the customer implements, not a Corveil certification.\n- name: ISO/IEC 42001\n  status: framework-mapping\n  url: https://corveil.com/trust/iso-42001\n\
  \  note: The standard certifies the management system, not Corveil.\ncontrol_categories:\n- name: Compliance & Certifications\n  controls: null\n- name: Infrastructure\n  controls: null\n- name: Data Handling\n  controls: null\n- name: Authentication & Access Control\n  controls: null\n- name: Application Security\n  controls: null\n- name: Subprocessors\n  controls: null\nsubprocessors:\n- name: Amazon Web Services (us-east-1)\n  entity: Amazon Web Services, Inc.\n  location: United States\n  purpose: Hosting, storage, key management, product email (Amazon SES)\n- name: Cursor (Anysphere)\n  entity: Anysphere, Inc.\n  location: United States\n  purpose: 'Runs Corveil''s AI workers: extraction, summaries and chat replies'\n- name: WorkOS\n  entity: WorkOS, Inc.\n  location: United States\n  purpose: Sign-in, single sign-on, directory sync, authentication email\n- name: Stripe\n  entity: Stripe, Inc.\n  location: United States\n  purpose: Billing\n- name: Anthropic (Claude Code\n  used\
  \ by our engineers): null\n  entity: Anthropic, PBC\n  location: United States\n  purpose: Production support by our engineers\n- name: Resend\n  entity: Plus Five Five, Inc. (Resend)\n  location: United States\n  purpose: Email from our website and status page\n- name: Slack (Corveil's workspace)\n  entity: Slack Technologies, LLC\n  location: United States\n  purpose: Sign-up notifications to our team; customer support over Slack Connect\nsubprocessor_count: 7\ndata_residency: Managed SaaS data resides in AWS us-east-1, in the United States.\nsbom: A CycloneDX SBOM is generated and published with every release.\nevidence:\n- source: https://corveil.com/trust\n  http_status: 200\n"
source_yaml_url: https://artifacts.apis.io/corveil-io/security/corveil-io-trust-center.yml
summary_line: trust center published
tags:
- Company
- AI Gateway
- Knowledge Graph
- MCP
- AI Governance
- LLM
- Agents
- Developer Tools
trust_url: https://corveil.com/trust
---
