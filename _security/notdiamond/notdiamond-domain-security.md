---
api_specs:
- filename: notdiamond-custom-routers-api-openapi.yml
  format: yaml
  label: Not Diamond Custom Routers API
  slug: notdiamond-custom-routers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notdiamond/openapi/notdiamond-custom-routers-api-openapi.yml
- filename: notdiamond-feedback-api-openapi.yml
  format: yaml
  label: Not Diamond Feedback API
  slug: notdiamond-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notdiamond/openapi/notdiamond-feedback-api-openapi.yml
- filename: notdiamond-model-routing-api-openapi.yml
  format: yaml
  label: Not Diamond Model Routing API
  slug: notdiamond-model-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notdiamond/openapi/notdiamond-model-routing-api-openapi.yml
- filename: notdiamond-models-api-openapi.yml
  format: yaml
  label: Not Diamond Models API
  slug: notdiamond-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notdiamond/openapi/notdiamond-models-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: notdiamond.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 25 22:15:40 2027 GMT
  host: www.notdiamond.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 17:19:04 2027 GMT
  host: docs.notdiamond.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 15:05:04 2027 GMT
  host: api.notdiamond.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Not Diamond Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Not Diamond, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Not Diamond
provider_slug: notdiamond
slug: notdiamond-domain-security
source_filename: notdiamond-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.notdiamond.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 22:15:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.notdiamond.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:19:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.notdiamond.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:05:04 2027 GMT\n  hsts: null\ndomains:\n- domain: notdiamond.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notdiamond/security/notdiamond-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Model Routing
- Router
- Orchestration
---
