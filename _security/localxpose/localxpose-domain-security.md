---
api_specs:
- filename: localxpose-openapi-generated.yml
  format: yaml
  label: xLab API
  slug: localxpose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localxpose/openapi/_ae-authored/localxpose-openapi-generated.yml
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
  domain: localxpose.io
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 19 05:06:22 2027 GMT
  host: localxpose.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: xLab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xLab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: xLab
provider_slug: localxpose
slug: localxpose-domain-security
source_filename: localxpose-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: localxpose.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:06:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: localxpose.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/localxpose/security/localxpose-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tunneling
- Developer Tools
- Security
- Cloud
- Networking
---
