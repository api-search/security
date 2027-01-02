---
api_specs:
- filename: savvly-comparisons-api-openapi.yml
  format: yaml
  label: Savvly Comparisons API
  slug: savvly-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savvly/openapi/savvly-comparisons-api-openapi.yml
- filename: savvly-product-api-openapi.yml
  format: yaml
  label: Savvly Product API
  slug: savvly-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savvly/openapi/savvly-product-api-openapi.yml
- filename: savvly-projections-api-openapi.yml
  format: yaml
  label: Savvly Projections API
  slug: savvly-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savvly/openapi/savvly-projections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: savvly.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb 15 06:52:43 2027 GMT
  host: savvly.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.savvly.com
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
name: Savvly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Savvly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Savvly
provider_slug: savvly
slug: savvly-domain-security
source_filename: savvly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: savvly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:52:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.savvly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: savvly.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/savvly/security/savvly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- A2A
---
