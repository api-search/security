---
api_specs:
- filename: cardealscore-com-explain-api-openapi.yml
  format: yaml
  label: DealScore Explain API
  slug: cardealscore-com-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-explain-api-openapi.yml
- filename: cardealscore-com-health-api-openapi.yml
  format: yaml
  label: DealScore Health API
  slug: cardealscore-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-health-api-openapi.yml
- filename: cardealscore-com-quote-check-api-openapi.yml
  format: yaml
  label: DealScore Quote Check API
  slug: cardealscore-com-quote-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-quote-check-api-openapi.yml
- filename: cardealscore-com-score-api-openapi.yml
  format: yaml
  label: DealScore Score API
  slug: cardealscore-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-score-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cardealscore.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 17:41:37 2027 GMT
  host: cardealscore.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DealScore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DealScore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DealScore
provider_slug: cardealscore-com
slug: cardealscore-com-domain-security
source_filename: cardealscore-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cardealscore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:41:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cardealscore.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cardealscore-com/security/cardealscore-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Used Car
- Artificial Intelligence
- Pricing
- MCP
---
