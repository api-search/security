---
api_specs:
- filename: studiomeyer-io-account-api-openapi.yml
  format: yaml
  label: studiomeyer-io Account API
  slug: studiomeyer-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-account-api-openapi.yml
- filename: studiomeyer-io-backfill-api-openapi.yml
  format: yaml
  label: studiomeyer-io Backfill API
  slug: studiomeyer-io-backfill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-backfill-api-openapi.yml
- filename: studiomeyer-io-case-study-api-openapi.yml
  format: yaml
  label: studiomeyer-io Case Study API
  slug: studiomeyer-io-case-study-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-case-study-api-openapi.yml
- filename: studiomeyer-io-consultation-api-openapi.yml
  format: yaml
  label: studiomeyer-io Consultation API
  slug: studiomeyer-io-consultation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-consultation-api-openapi.yml
- filename: studiomeyer-io-decide-api-openapi.yml
  format: yaml
  label: studiomeyer-io Decide API
  slug: studiomeyer-io-decide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-decide-api-openapi.yml
- filename: studiomeyer-io-docs-api-openapi.yml
  format: yaml
  label: studiomeyer-io Docs API
  slug: studiomeyer-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-docs-api-openapi.yml
- filename: studiomeyer-io-entity-api-openapi.yml
  format: yaml
  label: studiomeyer-io Entity API
  slug: studiomeyer-io-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-entity-api-openapi.yml
- filename: studiomeyer-io-export-api-openapi.yml
  format: yaml
  label: studiomeyer-io Export API
  slug: studiomeyer-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-export-api-openapi.yml
- filename: studiomeyer-io-generate-agents-json-api-openapi.yml
  format: yaml
  label: studiomeyer-io Generate Agents Json API
  slug: studiomeyer-io-generate-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-generate-agents-json-api-openapi.yml
- filename: studiomeyer-io-learn-api-openapi.yml
  format: yaml
  label: studiomeyer-io Learn API
  slug: studiomeyer-io-learn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-learn-api-openapi.yml
- filename: studiomeyer-io-memory-api-openapi.yml
  format: yaml
  label: studiomeyer-io Memory API
  slug: studiomeyer-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-memory-api-openapi.yml
- filename: studiomeyer-io-portfolio-api-openapi.yml
  format: yaml
  label: studiomeyer-io Portfolio API
  slug: studiomeyer-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-portfolio-api-openapi.yml
- filename: studiomeyer-io-quote-api-openapi.yml
  format: yaml
  label: studiomeyer-io Quote API
  slug: studiomeyer-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-quote-api-openapi.yml
- filename: studiomeyer-io-search-api-openapi.yml
  format: yaml
  label: studiomeyer-io Search API
  slug: studiomeyer-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-search-api-openapi.yml
- filename: studiomeyer-io-services-api-openapi.yml
  format: yaml
  label: studiomeyer-io Services API
  slug: studiomeyer-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-services-api-openapi.yml
- filename: studiomeyer-io-studiomeyer-memory-rest-api-api-openapi.yml
  format: yaml
  label: studiomeyer-io StudioMeyer Memory REST API
  slug: studiomeyer-io-studiomeyer-memory-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-studiomeyer-memory-rest-api-api-openapi.yml
- filename: studiomeyer-io-validate-webmcp-api-openapi.yml
  format: yaml
  label: studiomeyer-io Validate Webmcp API
  slug: studiomeyer-io-validate-webmcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomeyer-io/openapi/studiomeyer-io-validate-webmcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: studiomeyer.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 21 00:09:36 2027 GMT
  host: studiomeyer.io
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
- cert_expires: Jan 21 00:09:36 2027 GMT
  host: memory.studiomeyer.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: studiomeyer-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for studiomeyer-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: studiomeyer-io
provider_slug: studiomeyer-io
slug: studiomeyer-io-domain-security
source_filename: studiomeyer-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: studiomeyer.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:09:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: memory.studiomeyer.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:09:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: studiomeyer.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/studiomeyer-io/security/studiomeyer-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Web Design
- MCP
- Mallorca
---
