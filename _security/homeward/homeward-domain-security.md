---
api_specs:
- filename: homeward-buybox-api-openapi.yml
  format: yaml
  label: Homeward Buybox API
  slug: homeward-buybox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homeward/openapi/homeward-buybox-api-openapi.yml
- filename: homeward-finalization-api-openapi.yml
  format: yaml
  label: Homeward Finalization API
  slug: homeward-finalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homeward/openapi/homeward-finalization-api-openapi.yml
- filename: homeward-offer-requests-api-openapi.yml
  format: yaml
  label: Homeward Offer Requests API
  slug: homeward-offer-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homeward/openapi/homeward-offer-requests-api-openapi.yml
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
  domain: homeward.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - globalsign
  - google
  - postman
  - slack
  - twilio
hosts:
- cert_expires: Jan 24 18:45:10 2027 GMT
  host: www.homeward.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 12:58:22 2027 GMT
  host: api-docs.homeward.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: api.homeward.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Homeward Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Homeward, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Homeward
provider_slug: homeward
slug: homeward-domain-security
source_filename: homeward-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.homeward.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:45:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.homeward.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:58:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.homeward.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: homeward.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - globalsign\n  - google\n  - postman\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/homeward/security/homeward-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Home Finance
- Mortgage
- PropTech
- Cash Offer
- Title
- Lending
---
