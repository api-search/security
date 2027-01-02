---
api_specs:
- filename: estuary-auth-api-openapi.yml
  format: yaml
  label: Estuary Auth API
  slug: estuary-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-auth-api-openapi.yml
- filename: estuary-captures-api-openapi.yml
  format: yaml
  label: Estuary Captures API
  slug: estuary-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-captures-api-openapi.yml
- filename: estuary-collections-api-openapi.yml
  format: yaml
  label: Estuary Collections API
  slug: estuary-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-collections-api-openapi.yml
- filename: estuary-connectors-api-openapi.yml
  format: yaml
  label: Estuary Connectors API
  slug: estuary-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-connectors-api-openapi.yml
- filename: estuary-drafts-api-openapi.yml
  format: yaml
  label: Estuary Drafts API
  slug: estuary-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-drafts-api-openapi.yml
- filename: estuary-materializations-api-openapi.yml
  format: yaml
  label: Estuary Materializations API
  slug: estuary-materializations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-materializations-api-openapi.yml
- filename: estuary-publications-api-openapi.yml
  format: yaml
  label: Estuary Publications API
  slug: estuary-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-publications-api-openapi.yml
- filename: estuary-tenants-api-openapi.yml
  format: yaml
  label: Estuary Tenants API
  slug: estuary-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estuary/openapi/estuary-tenants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: estuary.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb 21 15:35:33 2027 GMT
  host: estuary.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:21:00 2027 GMT
  host: docs.estuary.dev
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
- cert_expires: Feb  6 04:18:28 2027 GMT
  host: api.estuary.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Estuary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Estuary, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Estuary
provider_slug: estuary
slug: estuary-domain-security
source_filename: estuary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: estuary.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:35:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.estuary.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:21:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.estuary.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:18:28 2027 GMT\n  hsts: null\ndomains:\n- domain: estuary.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n\
  \  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/estuary/security/estuary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Integration
- Streaming ETL
- Change Data Capture
- Real-Time Data
- Data Pipeline
---
