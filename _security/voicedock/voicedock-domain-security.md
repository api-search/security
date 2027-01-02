---
api_specs:
- filename: voicedock-api-openapi-generated.yml
  format: yaml
  label: VoiceDock api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicedock/openapi/_ae-authored/voicedock-api-openapi-generated.yml
- filename: voicedock-reference-openapi-generated.yml
  format: yaml
  label: VoiceDock reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicedock/openapi/_ae-authored/voicedock-reference-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voicedock.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 15:50:29 2027 GMT
  host: voicedock.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 15:50:29 2027 GMT
  host: doc.voicedock.ai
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
name: VoiceDock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VoiceDock, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VoiceDock
provider_slug: voicedock
slug: voicedock-domain-security
source_filename: voicedock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voicedock.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:50:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: doc.voicedock.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:50:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voicedock.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voicedock/security/voicedock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice AI
- Telephony
- Communications
- Platform
- EU-Sovereign
- On-Premises
---
