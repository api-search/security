---
api_specs:
- filename: stipop-openapi-generated.yml
  format: yaml
  label: Stipop Chat Sticker API
  slug: chat-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipop/openapi/_ae-authored/stipop-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stipop.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jun 13 00:17:37 2027 GMT
  host: studio.stipop.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stipop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stipop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stipop
provider_slug: stipop
slug: stipop-domain-security
source_filename: stipop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: studio.stipop.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 00:17:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stipop.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stipop/security/stipop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Stickers
- Messaging
- Chat
- SDK
- Content
- Social Media
---
