---
api_specs:
- filename: netstate-co-openapi-generated.yml
  format: yaml
  label: Netstate API
  slug: netstate-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netstate-co/openapi/_ae-authored/netstate-co-openapi-generated.yml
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
  domain: netstate.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 03:30:45 2027 GMT
  host: netstate.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 21:13:38 2027 GMT
  host: api.netstate.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Netstate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netstate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Netstate
provider_slug: netstate-co
slug: netstate-co-domain-security
source_filename: netstate-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netstate.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:30:45 2027 GMT\n  hsts: null\n- host: api.netstate.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:13:38 2027 GMT\n  hsts: null\ndomains:\n- domain: netstate.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netstate-co/security/netstate-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Business
- Data
- KYB
- Verification
---
