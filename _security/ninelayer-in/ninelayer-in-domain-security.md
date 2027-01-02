---
api_specs:
- filename: ninelayer-in-openapi-generated.yml
  format: yaml
  label: Ninelayer API
  slug: ninelayer-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninelayer-in/openapi/_ae-authored/ninelayer-in-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ninelayer.in
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 10:06:31 2027 GMT
  host: ninelayer.in
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: mcp.ninelayer.in
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ninelayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ninelayer, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ninelayer
provider_slug: ninelayer-in
slug: ninelayer-in-domain-security
source_filename: ninelayer-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ninelayer.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:06:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.ninelayer.in\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ninelayer.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ninelayer-in/security/ninelayer-in-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search
- Context
- Privacy
- Security
---
