---
api_specs:
- filename: inside-ad-openapi-generated.yml
  format: yaml
  label: Inside API
  slug: inside-ad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inside-ad/openapi/_ae-authored/inside-ad-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: inside.ad
    published: true
  dnssec: true
  dnssec_validated: false
  domain: inside.ad
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 11:57:31 2027 GMT
  host: inside.ad
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 15:49:08 2027 GMT
  host: app.inside.ad
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Inside Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inside, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Inside
provider_slug: inside-ad
slug: inside-ad-domain-security
source_filename: inside-ad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inside.ad\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:57:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.inside.ad\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:49:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: inside.ad\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: inside.ad\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/inside-ad/security/inside-ad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Creator Platform
- Advertising
- Monetization
- Collaboration
- Platform
---
