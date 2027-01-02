---
api_specs:
- filename: gtmworks-ai-change-api-openapi.yml
  format: yaml
  label: GTM Works Change API
  slug: gtmworks-ai-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-change-api-openapi.yml
- filename: gtmworks-ai-check-api-openapi.yml
  format: yaml
  label: GTM Works Check API
  slug: gtmworks-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-check-api-openapi.yml
- filename: gtmworks-ai-read-api-openapi.yml
  format: yaml
  label: GTM Works Read API
  slug: gtmworks-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-read-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gtmworks.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 21:51:17 2027 GMT
  host: gtmworks.ai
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
name: GTM Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GTM Works, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GTM Works
provider_slug: gtmworks-ai
slug: gtmworks-ai-domain-security
source_filename: gtmworks-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gtmworks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:51:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gtmworks.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gtmworks-ai/security/gtmworks-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales
- Go-To-Market
- Outbound
- Apollo.io
- MCP
- Sales Intelligence
---
