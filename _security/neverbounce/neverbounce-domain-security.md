---
api_specs:
- filename: neverbounce-account-api-openapi.yml
  format: yaml
  label: NeverBounce Account API
  slug: neverbounce-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-account-api-openapi.yml
- filename: neverbounce-jobs-api-openapi.yml
  format: yaml
  label: NeverBounce Jobs API
  slug: neverbounce-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-jobs-api-openapi.yml
- filename: neverbounce-single-api-openapi.yml
  format: yaml
  label: NeverBounce Single API
  slug: neverbounce-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-single-api-openapi.yml
- filename: neverbounce-poe-api-openapi.yml
  format: yaml
  label: NeverBounce POE API
  slug: neverbounce-poe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-poe-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neverbounce.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 29 09:09:28 2027 GMT
  host: www.neverbounce.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 28 15:23:11 2027 GMT
  host: developers.neverbounce.com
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
- cert_expires: Jan 29 09:09:28 2027 GMT
  host: api.neverbounce.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NeverBounce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NeverBounce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NeverBounce
provider_slug: neverbounce
slug: neverbounce-domain-security
source_filename: neverbounce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neverbounce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:09:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.neverbounce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:23:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.neverbounce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:09:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: neverbounce.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neverbounce/security/neverbounce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- Email Hygiene
- Deliverability
- Marketing
- List Cleaning
- Data Quality
- ZoomInfo
- Email
---
