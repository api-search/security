---
api_specs:
- filename: clay953f-credits-api-openapi.yml
  format: yaml
  label: Clay953f Credits API
  slug: clay953f-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-credits-api-openapi.yml
- filename: clay953f-me-api-openapi.yml
  format: yaml
  label: Clay953f Me API
  slug: clay953f-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-me-api-openapi.yml
- filename: clay953f-routines-api-openapi.yml
  format: yaml
  label: Clay953f Routines API
  slug: clay953f-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-routines-api-openapi.yml
- filename: clay953f-search-api-openapi.yml
  format: yaml
  label: Clay953f Search API
  slug: clay953f-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-search-api-openapi.yml
- filename: clay953f-tables-api-openapi.yml
  format: yaml
  label: Clay953f Tables API
  slug: clay953f-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-tables-api-openapi.yml
- filename: clay953f-workflowsruns-api-openapi.yml
  format: yaml
  label: Clay953f Workflows Runs API
  slug: clay953f-workflowsruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-workflowsruns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issuewild ";"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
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
- cert_expires: Jan 29 05:19:14 2027 GMT
  host: developers.clay.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: api.clay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clay953f Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clay953f, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clay953f
provider_slug: clay953f
slug: clay953f-domain-security
source_filename: clay953f-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 08:50:19 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: developers.clay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:19:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.clay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: clay.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clay953f/security/clay953f-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Marketplace
- CRM Enrichment
- AI Agents
---
