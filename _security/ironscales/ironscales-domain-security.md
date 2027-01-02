---
api_specs:
- filename: ironscales-authorization-api-openapi.yml
  format: yaml
  label: IRONSCALES Authorization API
  slug: ironscales-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-authorization-api-openapi.yml
- filename: ironscales-campaigns-api-openapi.yml
  format: yaml
  label: IRONSCALES Campaigns API
  slug: ironscales-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-campaigns-api-openapi.yml
- filename: ironscales-deepfake-api-openapi.yml
  format: yaml
  label: IRONSCALES Deepfake API
  slug: ironscales-deepfake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-deepfake-api-openapi.yml
- filename: ironscales-emails-api-openapi.yml
  format: yaml
  label: IRONSCALES Emails API
  slug: ironscales-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-emails-api-openapi.yml
- filename: ironscales-incident-api-openapi.yml
  format: yaml
  label: IRONSCALES Incident API
  slug: ironscales-incident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-incident-api-openapi.yml
- filename: ironscales-mailboxes-api-openapi.yml
  format: yaml
  label: IRONSCALES Mailboxes API
  slug: ironscales-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-mailboxes-api-openapi.yml
- filename: ironscales-mitigation-api-openapi.yml
  format: yaml
  label: IRONSCALES Mitigation API
  slug: ironscales-mitigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-mitigation-api-openapi.yml
- filename: ironscales-sat-api-openapi.yml
  format: yaml
  label: IRONSCALES SAT API
  slug: ironscales-sat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-sat-api-openapi.yml
- filename: ironscales-settings-api-openapi.yml
  format: yaml
  label: IRONSCALES Settings API
  slug: ironscales-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironscales/openapi/ironscales-settings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ironscales.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Feb 13 13:03:59 2027 GMT
  host: ironscales.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: mcp.ironscales.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: appapi.ironscales.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IRONSCALES Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IRONSCALES, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IRONSCALES
provider_slug: ironscales
slug: ironscales-domain-security
source_filename: ironscales-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ironscales.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:03:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.ironscales.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\n- host: appapi.ironscales.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ironscales.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/ironscales/security/ironscales-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Security
- Cybersecurity
- Phishing
- Anti-Phishing
- Business Email Compromise
- Account Takeover
- Threat Intelligence
- Incident Response
- Security Awareness Training
- Phishing Simulation
- Microsoft 365
- Google Workspace
- SOC Automation
- Deepfake Detection
- MCP
---
