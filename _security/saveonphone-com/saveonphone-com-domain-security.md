---
api_specs:
- filename: saveonphone-com-articles-api-openapi.yml
  format: yaml
  label: SaveOnPhone Articles API
  slug: saveonphone-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-articles-api-openapi.yml
- filename: saveonphone-com-carriers-api-openapi.yml
  format: yaml
  label: SaveOnPhone Carriers API
  slug: saveonphone-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-carriers-api-openapi.yml
- filename: saveonphone-com-comparisons-api-openapi.yml
  format: yaml
  label: SaveOnPhone Comparisons API
  slug: saveonphone-com-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-comparisons-api-openapi.yml
- filename: saveonphone-com-health-api-openapi.yml
  format: yaml
  label: SaveOnPhone Health API
  slug: saveonphone-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-health-api-openapi.yml
- filename: saveonphone-com-plans-api-openapi.yml
  format: yaml
  label: SaveOnPhone Plans API
  slug: saveonphone-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-plans-api-openapi.yml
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
  domain: saveonphone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 06:55:42 2027 GMT
  host: saveonphone.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SaveOnPhone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SaveOnPhone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SaveOnPhone
provider_slug: saveonphone-com
slug: saveonphone-com-domain-security
source_filename: saveonphone-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saveonphone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:55:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: saveonphone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saveonphone-com/security/saveonphone-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Consumer
- Mobile
- Comparison
- US
---
