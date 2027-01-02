---
api_specs:
- filename: reka-clips-api-openapi.yml
  format: yaml
  label: Reka Clips API
  slug: reka-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-clips-api-openapi.yml
- filename: reka-models-api-openapi.yml
  format: yaml
  label: Reka Models API
  slug: reka-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-models-api-openapi.yml
- filename: reka-qa-api-openapi.yml
  format: yaml
  label: Reka QA API
  slug: reka-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-qa-api-openapi.yml
- filename: reka-research-api-openapi.yml
  format: yaml
  label: Reka Research API
  slug: reka-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-research-api-openapi.yml
- filename: reka-search-api-openapi.yml
  format: yaml
  label: Reka Search API
  slug: reka-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-search-api-openapi.yml
- filename: reka-speech-api-openapi.yml
  format: yaml
  label: Reka Speech API
  slug: reka-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-speech-api-openapi.yml
- filename: reka-videogroups-api-openapi.yml
  format: yaml
  label: Reka VideoGroups API
  slug: reka-videogroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-videogroups-api-openapi.yml
- filename: reka-videos-api-openapi.yml
  format: yaml
  label: Reka Videos API
  slug: reka-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-videos-api-openapi.yml
- filename: reka-chat-completions-api-openapi.yml
  format: yaml
  label: Reka Chat Completions API
  slug: reka-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reka/openapi/reka-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reka.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Jan 30 05:36:10 2027 GMT
  host: reka.ai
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
- cert_expires: Jan 22 12:44:46 2027 GMT
  host: docs.reka.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 00:03:30 2027 GMT
  host: api.reka.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reka, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Reka
provider_slug: reka
slug: reka-domain-security
source_filename: reka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reka.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:36:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.reka.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:44:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.reka.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:03:30 2027 GMT\n  hsts: null\ndomains:\n- domain: reka.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reka/security/reka-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Multi-Modal
- LLM
- Speech
- Foundation Models
- OpenAI-Compatible
- SDK
- Enterprise
- On-Premises
- Computer Vision
---
