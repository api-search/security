---
api_specs:
- filename: veed-io-clean-audio-api-openapi.yml
  format: yaml
  label: VEED Clean Audio API
  slug: veed-io-clean-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-clean-audio-api-openapi.yml
- filename: veed-io-dubbing-api-openapi.yml
  format: yaml
  label: VEED Dubbing API
  slug: veed-io-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-dubbing-api-openapi.yml
- filename: veed-io-fabric-1-0-api-openapi.yml
  format: yaml
  label: VEED Fabric 1.0 API
  slug: veed-io-fabric-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-fabric-1-0-api-openapi.yml
- filename: veed-io-lipsync-2-0-api-openapi.yml
  format: yaml
  label: VEED Lipsync 2.0 API
  slug: veed-io-lipsync-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-lipsync-2-0-api-openapi.yml
- filename: veed-io-reframe-api-openapi.yml
  format: yaml
  label: VEED Reframe API
  slug: veed-io-reframe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-reframe-api-openapi.yml
- filename: veed-io-video-background-removal-api-openapi.yml
  format: yaml
  label: VEED Video Background Removal API
  slug: veed-io-video-background-removal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-video-background-removal-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: veed.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 21 14:31:53 2027 GMT
  host: veed.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 14:31:53 2027 GMT
  host: api.veed.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VEED Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VEED, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VEED
provider_slug: veed-io
slug: veed-io-domain-security
source_filename: veed-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veed.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:31:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.veed.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:31:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: veed.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veed-io/security/veed-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Artificial Intelligence
- Creation
- Platform
- Software-as-a-Service
---
