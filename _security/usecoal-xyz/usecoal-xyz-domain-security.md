---
api_specs:
- filename: usecoal-xyz-openapi-generated.yml
  format: yaml
  label: Coal API
  slug: usecoal-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecoal-xyz/openapi/_ae-authored/usecoal-xyz-openapi-generated.yml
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
  domain: usecoal.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 14:05:23 2027 GMT
  host: www.usecoal.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 15:32:44 2027 GMT
  host: api.usecoal.xyz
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
name: Coal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coal, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Coal
provider_slug: usecoal-xyz
slug: usecoal-xyz-domain-security
source_filename: usecoal-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usecoal.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:05:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usecoal.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:32:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usecoal.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usecoal-xyz/security/usecoal-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Cryptocurrency
- Paywalls
- Subscription
- Revenue Splits
- Non-custodial
---
