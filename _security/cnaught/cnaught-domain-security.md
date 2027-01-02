---
api_specs:
- filename: cnaught-cnaught-api-api-openapi.yml
  format: yaml
  label: CNaught CNaught API
  slug: cnaught-cnaught-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnaught/openapi/cnaught-cnaught-api-api-openapi.yml
- filename: cnaught-orders-api-openapi.yml
  format: yaml
  label: CNaught Orders API
  slug: cnaught-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnaught/openapi/cnaught-orders-api-openapi.yml
- filename: cnaught-subaccounts-api-openapi.yml
  format: yaml
  label: CNaught Subaccounts API
  slug: cnaught-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnaught/openapi/cnaught-subaccounts-api-openapi.yml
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
  domain: cnaught.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 07:06:32 2027 GMT
  host: www.cnaught.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 10:38:04 2027 GMT
  host: docs.cnaught.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: api.cnaught.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CNaught Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CNaught, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CNaught
provider_slug: cnaught
slug: cnaught-domain-security
source_filename: cnaught-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cnaught.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:06:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cnaught.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 10:38:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cnaught.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cnaught.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cnaught/security/cnaught-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Climate
- Carbon Credits
- Sustainability
---
