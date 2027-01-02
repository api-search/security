---
api_specs:
- filename: hortosapp-com-quote-api-openapi.yml
  format: yaml
  label: hortosapp-com Quote API
  slug: hortosapp-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hortosapp-com/openapi/hortosapp-com-quote-api-openapi.yml
- filename: hortosapp-com-search-api-openapi.yml
  format: yaml
  label: hortosapp-com Search API
  slug: hortosapp-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hortosapp-com/openapi/hortosapp-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hortosapp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 18:35:41 2027 GMT
  host: hortosapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 18:35:41 2027 GMT
  host: au.hortosapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: hortosapp-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for hortosapp-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: hortosapp-com
provider_slug: hortosapp-com
slug: hortosapp-com-domain-security
source_filename: hortosapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hortosapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:35:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: au.hortosapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:35:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hortosapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hortosapp-com/security/hortosapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Horticulture
- Marketplace
- Wholesale
- Plant Data
---
