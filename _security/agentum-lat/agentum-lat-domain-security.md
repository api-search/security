---
api_specs:
- filename: agentum-lat-business-intelligence-api-openapi.yml
  format: yaml
  label: AGENTUM Business Intelligence API
  slug: agentum-lat-business-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentum-lat/openapi/agentum-lat-business-intelligence-api-openapi.yml
- filename: agentum-lat-company-intelligence-api-openapi.yml
  format: yaml
  label: AGENTUM Company Intelligence API
  slug: agentum-lat-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentum-lat/openapi/agentum-lat-company-intelligence-api-openapi.yml
- filename: agentum-lat-counterparty-verification-api-openapi.yml
  format: yaml
  label: AGENTUM Counterparty Verification API
  slug: agentum-lat-counterparty-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentum-lat/openapi/agentum-lat-counterparty-verification-api-openapi.yml
- filename: agentum-lat-finance-api-openapi.yml
  format: yaml
  label: AGENTUM Finance API
  slug: agentum-lat-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentum-lat/openapi/agentum-lat-finance-api-openapi.yml
- filename: agentum-lat-verification-api-openapi.yml
  format: yaml
  label: AGENTUM Verification API
  slug: agentum-lat-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentum-lat/openapi/agentum-lat-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:alertas@agentumtecnologia.com.br"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: agentum.lat
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 05:39:42 2027 GMT
  host: agentum.lat
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:06:22 2027 GMT
  host: business.agentum.lat
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AGENTUM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AGENTUM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AGENTUM
provider_slug: agentum-lat
slug: agentum-lat-domain-security
source_filename: agentum-lat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentum.lat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:39:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: business.agentum.lat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:06:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agentum.lat\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:alertas@agentumtecnologia.com.br\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentum-lat/security/agentum-lat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Business Intelligence
- KYB
- Company Data
- Compliance
- Brazil
- x402
- Agentic Commerce
- Exchange Rates
- Address Verification
- Economic Data
- MCP
- A2A
- Agents
---
