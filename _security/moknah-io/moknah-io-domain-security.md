---
api_specs:
- filename: moknah-io-mobile-api-openapi.yml
  format: yaml
  label: Moknah Mobile API
  slug: moknah-io-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-mobile-api-openapi.yml
- filename: moknah-io-notifications-api-openapi.yml
  format: yaml
  label: Moknah Notifications API
  slug: moknah-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-notifications-api-openapi.yml
- filename: moknah-io-process-text-api-openapi.yml
  format: yaml
  label: Moknah Process Text API
  slug: moknah-io-process-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-process-text-api-openapi.yml
- filename: moknah-io-stt-api-openapi.yml
  format: yaml
  label: Moknah STT API
  slug: moknah-io-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-stt-api-openapi.yml
- filename: moknah-io-tts-api-openapi.yml
  format: yaml
  label: Moknah TTS API
  slug: moknah-io-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-tts-api-openapi.yml
- filename: moknah-io-voices-api-openapi.yml
  format: yaml
  label: Moknah Voices API
  slug: moknah-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-voices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moknah.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 00:18:59 2027 GMT
  host: moknah.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moknah Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moknah, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Moknah
provider_slug: moknah-io
slug: moknah-io-domain-security
source_filename: moknah-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moknah.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:18:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: moknah.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moknah-io/security/moknah-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Text-to-Speech
- Speech-to-Text
- Voice AI
- Arabic
- Audiobooks
- MCP
- Voice Cloning
---
