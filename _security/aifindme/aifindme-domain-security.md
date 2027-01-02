---
api_specs:
- filename: aifindme-businesses-api-openapi.yml
  format: yaml
  label: AI Find Me Businesses API
  slug: aifindme-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifindme/openapi/aifindme-businesses-api-openapi.yml
- filename: aifindme-directory-api-openapi.yml
  format: yaml
  label: AI Find Me Directory API
  slug: aifindme-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifindme/openapi/aifindme-directory-api-openapi.yml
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
  domain: aifindme.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 12:03:08 2027 GMT
  host: aifindme.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Find Me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Find Me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AI Find Me
provider_slug: aifindme
slug: aifindme-domain-security
source_filename: aifindme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aifindme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:03:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aifindme.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aifindme/security/aifindme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Directory
- Artificial Intelligence
- Business
- Free
---
