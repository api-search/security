---
api_specs:
- filename: tachlestools-com-account-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Account API
  slug: tachlestools-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-account-api-openapi.yml
- filename: tachlestools-com-holidays-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Holidays API
  slug: tachlestools-com-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-holidays-api-openapi.yml
- filename: tachlestools-com-working-days-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Working days API
  slug: tachlestools-com-working-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-working-days-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tachlestools.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 23:03:17 2027 GMT
  host: tachlestools.com
  hsts: false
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
- cert_expires: Feb  8 07:45:39 2027 GMT
  host: api.tachlestools.com
  hsts: null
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
name: Business Days API (Tachles Tools) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Business Days API (Tachles Tools), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Business Days API (Tachles Tools)
provider_slug: tachlestools-com
slug: tachlestools-com-domain-security
source_filename: tachlestools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tachlestools.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:03:17 2027 GMT\n  hsts: false\n- host: api.tachlestools.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:45:39 2027 GMT\n  hsts: null\ndomains:\n- domain: tachlestools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tachlestools-com/security/tachlestools-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Business Days
- Holiday Calendar
- Developer Tools
- Date Calculation
- Working Days
---
