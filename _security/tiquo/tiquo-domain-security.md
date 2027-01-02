---
api_specs:
- filename: tiquo-openapi-generated.yml
  format: yaml
  label: Tiquo Hospitality API
  slug: tiquo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiquo/openapi/_ae-authored/tiquo-openapi-generated.yml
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
  domain: tiquo.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 17:00:08 2027 GMT
  host: www.tiquo.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 16:23:52 2027 GMT
  host: docs.tiquo.co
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
name: Tiquo Hospitality Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiquo Hospitality, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tiquo Hospitality
provider_slug: tiquo
slug: tiquo-domain-security
source_filename: tiquo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tiquo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:00:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tiquo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:23:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tiquo.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiquo/security/tiquo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Point-of-Sale
- Booking
- Payments
- Membership
- Marketing
- Hospitality Software
- Multi‑location Management
- Analytics
---
