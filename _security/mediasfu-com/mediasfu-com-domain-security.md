---
api_specs:
- filename: mediasfu-com-openapi-generated.yml
  format: yaml
  label: MediaSFU API
  slug: mediasfu-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediasfu-com/openapi/_ae-authored/mediasfu-com-openapi-generated.yml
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
  domain: mediasfu.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 17:31:03 2027 GMT
  host: mediasfu.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <node>.mediasfu.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MediaSFU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MediaSFU, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MediaSFU
provider_slug: mediasfu-com
slug: mediasfu-com-domain-security
source_filename: mediasfu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mediasfu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:31:03 2027 GMT\n  hsts: false\n- host: <node>.mediasfu.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mediasfu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mediasfu-com/security/mediasfu-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video
- Voice
- Artificial Intelligence
- WebRTC
- SDK
- Real-Time Communication
- Live Translation
- Meetings
---
