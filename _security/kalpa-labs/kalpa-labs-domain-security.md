---
api_specs:
- filename: kalpa-labs-meta-api-openapi.yml
  format: yaml
  label: Kalpa Labs Meta API
  slug: kalpa-labs-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalpa-labs/openapi/kalpa-labs-meta-api-openapi.yml
- filename: kalpa-labs-speech-api-openapi.yml
  format: yaml
  label: Kalpa Labs Speech API
  slug: kalpa-labs-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalpa-labs/openapi/kalpa-labs-speech-api-openapi.yml
- filename: kalpa-labs-usage-api-openapi.yml
  format: yaml
  label: Kalpa Labs Usage API
  slug: kalpa-labs-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalpa-labs/openapi/kalpa-labs-usage-api-openapi.yml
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
  domain: kalpalabs.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 12:54:15 2027 GMT
  host: kalpalabs.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 01:41:07 2027 GMT
  host: docs.kalpalabs.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 31 17:44:58 2027 GMT
  host: api.kalpalabs.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kalpa Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kalpa Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kalpa Labs
provider_slug: kalpa-labs
slug: kalpa-labs-domain-security
source_filename: kalpa-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kalpalabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:54:15 2027 GMT\n  hsts: false\n- host: docs.kalpalabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:41:07 2027 GMT\n  hsts: false\n- host: api.kalpalabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 17:44:58 2027 GMT\n  hsts: null\ndomains:\n- domain: kalpalabs.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kalpa-labs/security/kalpa-labs-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Speech
- Text-to-Speech
- Voice
- Audio
- Conversational AI
- Machine Learning
- Artificial Intelligence
- Real-Time
---
