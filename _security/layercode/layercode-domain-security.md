---
api_specs:
- filename: layercode-asyncapi.yml
  format: yaml
  label: Layercode Realtime Voice API
  slug: layercode-realtime-voice-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/layercode/asyncapi/layercode-asyncapi.yml
- filename: layercode-asyncapi.yml
  format: yaml
  label: Layercode Webhooks API
  slug: layercode-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/layercode/asyncapi/layercode-asyncapi.yml
- filename: layercode-agents-api-openapi.yml
  format: yaml
  label: Layercode Agents API
  slug: layercode-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercode/openapi/layercode-agents-api-openapi.yml
- filename: layercode-calls-api-openapi.yml
  format: yaml
  label: Layercode Calls API
  slug: layercode-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercode/openapi/layercode-calls-api-openapi.yml
- filename: layercode-sessions-api-openapi.yml
  format: yaml
  label: Layercode Sessions API
  slug: layercode-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercode/openapi/layercode-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@layercode.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: layercode.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
  - stripe
hosts:
- cert_expires: Mar  3 17:00:10 2027 GMT
  host: layercode.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 10:55:13 2027 GMT
  host: docs.layercode.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.layercode.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Layercode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Layercode, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Layercode
provider_slug: layercode
slug: layercode-domain-security
source_filename: layercode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layercode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:00:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.layercode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:55:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.layercode.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: layercode.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@layercode.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layercode/security/layercode-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Voice
- Voice Agents
- Real-Time
- Low Latency
---
