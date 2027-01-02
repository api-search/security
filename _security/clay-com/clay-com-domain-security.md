---
api_specs:
- filename: clay-com-me-api-openapi.yml
  format: yaml
  label: Clay Me API
  slug: clay-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay-com/openapi/clay-com-me-api-openapi.yml
- filename: clay-com-routines-api-openapi.yml
  format: yaml
  label: Clay Routines API
  slug: clay-com-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay-com/openapi/clay-com-routines-api-openapi.yml
- filename: clay-com-search-api-openapi.yml
  format: yaml
  label: Clay Search API
  slug: clay-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay-com/openapi/clay-com-search-api-openapi.yml
- filename: clay-com-tables-api-openapi.yml
  format: yaml
  label: Clay Tables API
  slug: clay-com-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay-com/openapi/clay-com-tables-api-openapi.yml
- filename: clay-com-credits-api-openapi.yml
  format: yaml
  label: Clay Credits API
  slug: clay-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay-com/openapi/clay-com-credits-api-openapi.yml
- filename: clay-com-workflowsruns-api-openapi.yml
  format: yaml
  label: Clay Workflows Runs API
  slug: clay-com-workflowsruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay-com/openapi/clay-com-workflowsruns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jun 17 08:50:19 2027 GMT
  host: www.clay.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 08:18:33 2027 GMT
  host: university.clay.com
  hsts: false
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
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: app.clay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clay
provider_slug: clay-com
slug: clay-com-domain-security
source_filename: clay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 08:50:19 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: university.clay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:18:33 2027 GMT\n  hsts: false\n- host: app.clay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clay.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0\
  \ issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clay-com/security/clay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Prospecting
- Go-To-Market
- Sales
- Data Enrichment
- Automation
- Artificial Intelligence
- Webhook
- A2A
---
