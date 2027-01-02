---
api_specs:
- filename: lmnt-ai-api-openapi.yml
  format: yaml
  label: LMNT Ai API
  slug: lmnt-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lmnt/openapi/lmnt-ai-api-openapi.yml
- filename: lmnt-health-check-api-openapi.yml
  format: yaml
  label: LMNT Health Check API
  slug: lmnt-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lmnt/openapi/lmnt-health-check-api-openapi.yml
- filename: lmnt-speech-api-openapi.yml
  format: yaml
  label: LMNT Speech API
  slug: lmnt-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lmnt/openapi/lmnt-speech-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lmnt.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 09:04:22 2027 GMT
  host: www.lmnt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 20:51:13 2027 GMT
  host: docs.lmnt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.lmnt.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LMNT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LMNT, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: LMNT
provider_slug: lmnt
slug: lmnt-domain-security
source_filename: lmnt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lmnt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 09:04:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.lmnt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:51:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lmnt.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: lmnt.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lmnt/security/lmnt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Text-to-Speech
- Voice Synthesis
- Voice Cloning
- Audio Streaming
- Conversational AI
- Low Latency
- Real-Time Audio
---
