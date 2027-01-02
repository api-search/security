---
api_specs:
- filename: buyapi-ai-openapi-generated.yml
  format: yaml
  label: BuyAPI API
  slug: buyapi-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyapi-ai/openapi/_ae-authored/buyapi-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: buyapi.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 17:06:23 2027 GMT
  host: buyapi.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.buyapi.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BuyAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuyAPI, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: BuyAPI
provider_slug: buyapi-ai
slug: buyapi-ai-domain-security
source_filename: buyapi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buyapi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:06:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.buyapi.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: buyapi.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buyapi-ai/security/buyapi-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Developer Tools
- MCP
- Vendor Intelligence
- Platform
---
