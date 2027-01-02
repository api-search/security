---
api_specs:
- filename: roexaudio-openapi-generated.yml
  format: yaml
  label: RoEx Tonn API
  slug: roexaudio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roexaudio/openapi/_ae-authored/roexaudio-openapi-generated.yml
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
  domain: roexaudio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 10:09:40 2027 GMT
  host: tonn-portal.roexaudio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 08:01:05 2027 GMT
  host: tonn.roexaudio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RoEx Tonn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoEx Tonn, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: RoEx Tonn
provider_slug: roexaudio
slug: roexaudio-domain-security
source_filename: roexaudio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tonn-portal.roexaudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:09:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tonn.roexaudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:01:05 2027 GMT\n  hsts: null\ndomains:\n- domain: roexaudio.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roexaudio/security/roexaudio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audio Mixing
- Mastering
- Post‑Production
- Cloud Audio Processing
- Credits‑Based Pricing
- Multitrack Mixing
---
