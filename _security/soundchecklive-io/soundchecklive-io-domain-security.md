---
api_specs:
- filename: soundchecklive-io-openapi-generated.yml
  format: yaml
  label: soundchecklive-io API
  slug: soundchecklive-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundchecklive-io/openapi/_ae-authored/soundchecklive-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: soundchecklive.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 01:07:31 2027 GMT
  host: soundchecklive.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 20:25:45 2027 GMT
  host: docs.soundchecklive.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 14:28:56 2027 GMT
  host: api.soundchecklive.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: soundchecklive-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for soundchecklive-io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: soundchecklive-io
provider_slug: soundchecklive-io
slug: soundchecklive-io-domain-security
source_filename: soundchecklive-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soundchecklive.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:07:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.soundchecklive.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:25:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.soundchecklive.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:28:56 2027 GMT\n  hsts: false\ndomains:\n- domain: soundchecklive.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soundchecklive-io/security/soundchecklive-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Crew Management
- Live Events
- Software
- Entertainment
- Scheduling
---
