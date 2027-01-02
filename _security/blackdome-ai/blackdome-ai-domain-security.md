---
api_specs:
- filename: blackdome-ai-blackdome-api-openapi.yml
  format: yaml
  label: BlackDome Blackdome API
  slug: blackdome-ai-blackdome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-blackdome-api-openapi.yml
- filename: blackdome-ai-blackdome-tenants-api-openapi.yml
  format: yaml
  label: BlackDome Blackdome Tenants API
  slug: blackdome-ai-blackdome-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-blackdome-tenants-api-openapi.yml
- filename: blackdome-ai-credentials-api-openapi.yml
  format: yaml
  label: BlackDome Credentials API
  slug: blackdome-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-credentials-api-openapi.yml
- filename: blackdome-ai-customer-threat-intelligence-api-openapi.yml
  format: yaml
  label: BlackDome Customer Threat Intelligence API
  slug: blackdome-ai-customer-threat-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-customer-threat-intelligence-api-openapi.yml
- filename: blackdome-ai-threat-intel-api-openapi.yml
  format: yaml
  label: BlackDome Threat Intel API
  slug: blackdome-ai-threat-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-threat-intel-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blackdome.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 11:23:07 2027 GMT
  host: blackdome.ai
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
name: BlackDome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlackDome, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BlackDome
provider_slug: blackdome-ai
slug: blackdome-ai-domain-security
source_filename: blackdome-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blackdome.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:23:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blackdome.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blackdome-ai/security/blackdome-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Threat Intelligence
- Cybersecurity
- Honeypots
- Indicators of Compromise
- STIX
- Phishing
- MCP
---
