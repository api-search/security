---
api_specs:
- filename: rasa-domain-api-openapi.yml
  format: yaml
  label: Rasa Domain API
  slug: rasa-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasa/openapi/rasa-domain-api-openapi.yml
- filename: rasa-model-api-openapi.yml
  format: yaml
  label: Rasa Model API
  slug: rasa-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasa/openapi/rasa-model-api-openapi.yml
- filename: rasa-rasa-sdk-action-server-endpoint-api-openapi.yml
  format: yaml
  label: Rasa SDK Action Server Endpoint API
  slug: rasa-rasa-sdk-action-server-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasa/openapi/rasa-rasa-sdk-action-server-endpoint-api-openapi.yml
- filename: rasa-server-information-api-openapi.yml
  format: yaml
  label: Rasa Server Information API
  slug: rasa-server-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasa/openapi/rasa-server-information-api-openapi.yml
- filename: rasa-tracker-api-openapi.yml
  format: yaml
  label: Rasa Tracker API
  slug: rasa-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasa/openapi/rasa-tracker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rasa.com
  mta_sts: false
  mx: 5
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
- cert_expires: Jan 21 15:22:19 2027 GMT
  host: rasa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rasa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rasa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rasa
provider_slug: rasa
slug: rasa-domain-security
source_filename: rasa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rasa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:22:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rasa.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rasa/security/rasa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Chatbots
- Voice Assistant
- Natural Language Understanding
- LLM
- Machine Learning
- Agents
---
