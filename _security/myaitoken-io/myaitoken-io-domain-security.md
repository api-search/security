---
api_specs:
- filename: myaitoken-io-billing-api-openapi.yml
  format: yaml
  label: MyAi Network Billing API
  slug: myaitoken-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-billing-api-openapi.yml
- filename: myaitoken-io-confirm-api-openapi.yml
  format: yaml
  label: MyAi Network Confirm API
  slug: myaitoken-io-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-confirm-api-openapi.yml
- filename: myaitoken-io-healthz-api-openapi.yml
  format: yaml
  label: MyAi Network Healthz API
  slug: myaitoken-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-healthz-api-openapi.yml
- filename: myaitoken-io-incidents-api-openapi.yml
  format: yaml
  label: MyAi Network Incidents API
  slug: myaitoken-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-incidents-api-openapi.yml
- filename: myaitoken-io-incidents-json-api-openapi.yml
  format: yaml
  label: MyAi Network Incidents.json API
  slug: myaitoken-io-incidents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-incidents-json-api-openapi.yml
- filename: myaitoken-io-inference-api-openapi.yml
  format: yaml
  label: MyAi Network Inference API
  slug: myaitoken-io-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-inference-api-openapi.yml
- filename: myaitoken-io-keys-api-openapi.yml
  format: yaml
  label: MyAi Network Keys API
  slug: myaitoken-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-keys-api-openapi.yml
- filename: myaitoken-io-kyt-infinihash-api-openapi.yml
  format: yaml
  label: MyAi Network KYT (Infinihash) API
  slug: myaitoken-io-kyt-infinihash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-kyt-infinihash-api-openapi.yml
- filename: myaitoken-io-status-infinihash-com-api-openapi.yml
  format: yaml
  label: MyAi Network Status.infinihash.com API
  slug: myaitoken-io-status-infinihash-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-status-infinihash-com-api-openapi.yml
- filename: myaitoken-io-status-json-api-openapi.yml
  format: yaml
  label: MyAi Network Status.json API
  slug: myaitoken-io-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-status-json-api-openapi.yml
- filename: myaitoken-io-subscribe-api-openapi.yml
  format: yaml
  label: MyAi Network Subscribe API
  slug: myaitoken-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-subscribe-api-openapi.yml
- filename: myaitoken-io-transcription-api-openapi.yml
  format: yaml
  label: MyAi Network Transcription API
  slug: myaitoken-io-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-transcription-api-openapi.yml
- filename: myaitoken-io-unsubscribe-api-openapi.yml
  format: yaml
  label: MyAi Network Unsubscribe API
  slug: myaitoken-io-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-unsubscribe-api-openapi.yml
- filename: myaitoken-io-chat-completions-api-openapi.yml
  format: yaml
  label: MyAi Network Chat Completions API
  slug: myaitoken-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: myaitoken.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 10:46:22 2027 GMT
  host: myaitoken.io
  hsts: true
  hsts_max_age: 31536000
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
name: MyAi Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyAi Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MyAi Network
provider_slug: myaitoken-io
slug: myaitoken-io-domain-security
source_filename: myaitoken-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myaitoken.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 10:46:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: myaitoken.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myaitoken-io/security/myaitoken-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- GPU
- Transcription
- Speech-to-Text
- Decentralized Compute
---
