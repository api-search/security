---
api_specs:
- filename: faros-account-api-openapi.yml
  format: yaml
  label: Faros AI Account API
  slug: faros-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faros/openapi/faros-account-api-openapi.yml
- filename: faros-events-api-openapi.yml
  format: yaml
  label: Faros AI Events API
  slug: faros-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faros/openapi/faros-events-api-openapi.yml
- filename: faros-graphs-api-openapi.yml
  format: yaml
  label: Faros AI Graphs API
  slug: faros-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faros/openapi/faros-graphs-api-openapi.yml
- filename: faros-ingestion-api-openapi.yml
  format: yaml
  label: Faros AI Ingestion API
  slug: faros-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faros/openapi/faros-ingestion-api-openapi.yml
- filename: faros-webhooks-api-openapi.yml
  format: yaml
  label: Faros AI Webhooks API
  slug: faros-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faros/openapi/faros-webhooks-api-openapi.yml
- filename: faros-graph-ql-api-openapi.yml
  format: yaml
  label: Faros AI Graph QL API
  slug: faros-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faros/openapi/faros-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: faros.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 02:09:00 2027 GMT
  host: www.faros.ai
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
- cert_expires: Feb  4 05:21:14 2027 GMT
  host: docs.faros.ai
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
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: prod.api.faros.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Faros AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Faros AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Faros AI
provider_slug: faros
slug: faros-domain-security
source_filename: faros-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.faros.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 02:09:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.faros.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:21:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod.api.faros.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: faros.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild\
  \ \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/faros/security/faros-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Engineering Operations
- Software Engineering Intelligence
- SEI
- DORA Metrics
- Developer Productivity
- Data Ingestion
---
