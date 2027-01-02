---
api_specs:
- filename: manhourplan-com-approvals-api-openapi.yml
  format: yaml
  label: ManHourPlan Approvals API
  slug: manhourplan-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-approvals-api-openapi.yml
- filename: manhourplan-com-balance-api-openapi.yml
  format: yaml
  label: ManHourPlan Balance API
  slug: manhourplan-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-balance-api-openapi.yml
- filename: manhourplan-com-checkout-api-openapi.yml
  format: yaml
  label: ManHourPlan Checkout API
  slug: manhourplan-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-checkout-api-openapi.yml
- filename: manhourplan-com-company-enrich-api-openapi.yml
  format: yaml
  label: ManHourPlan Company Enrich API
  slug: manhourplan-com-company-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-company-enrich-api-openapi.yml
- filename: manhourplan-com-domain-api-openapi.yml
  format: yaml
  label: ManHourPlan Domain API
  slug: manhourplan-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-domain-api-openapi.yml
- filename: manhourplan-com-drain-forensics-api-openapi.yml
  format: yaml
  label: ManHourPlan Drain Forensics API
  slug: manhourplan-com-drain-forensics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-drain-forensics-api-openapi.yml
- filename: manhourplan-com-headers-api-openapi.yml
  format: yaml
  label: ManHourPlan Headers API
  slug: manhourplan-com-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-headers-api-openapi.yml
- filename: manhourplan-com-injection-api-openapi.yml
  format: yaml
  label: ManHourPlan Injection API
  slug: manhourplan-com-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-injection-api-openapi.yml
- filename: manhourplan-com-links-api-openapi.yml
  format: yaml
  label: ManHourPlan Links API
  slug: manhourplan-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-links-api-openapi.yml
- filename: manhourplan-com-read-api-openapi.yml
  format: yaml
  label: ManHourPlan Read API
  slug: manhourplan-com-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-read-api-openapi.yml
- filename: manhourplan-com-site-audit-api-openapi.yml
  format: yaml
  label: ManHourPlan Site Audit API
  slug: manhourplan-com-site-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-site-audit-api-openapi.yml
- filename: manhourplan-com-sitedoctor-audit-api-openapi.yml
  format: yaml
  label: ManHourPlan Sitedoctor Audit API
  slug: manhourplan-com-sitedoctor-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-sitedoctor-audit-api-openapi.yml
- filename: manhourplan-com-status-api-openapi.yml
  format: yaml
  label: ManHourPlan Status API
  slug: manhourplan-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-status-api-openapi.yml
- filename: manhourplan-com-token-safety-api-openapi.yml
  format: yaml
  label: ManHourPlan Token Safety API
  slug: manhourplan-com-token-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-token-safety-api-openapi.yml
- filename: manhourplan-com-txtrace-api-openapi.yml
  format: yaml
  label: ManHourPlan Txtrace API
  slug: manhourplan-com-txtrace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-txtrace-api-openapi.yml
- filename: manhourplan-com-verify-email-api-openapi.yml
  format: yaml
  label: ManHourPlan Verify Email API
  slug: manhourplan-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-verify-email-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manhourplan.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 19 04:53:11 2027 GMT
  host: manhourplan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ManHourPlan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ManHourPlan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ManHourPlan
provider_slug: manhourplan-com
slug: manhourplan-com-domain-security
source_filename: manhourplan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manhourplan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 04:53:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: manhourplan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manhourplan-com/security/manhourplan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Helicopter MRO
- Man-Hour Planning
- MCP
- x402
- AI Agents
- Web Scraping
- Email Verification
- Solana
- Website Audit
---
