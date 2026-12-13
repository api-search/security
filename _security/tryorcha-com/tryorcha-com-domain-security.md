---
api_specs:
- filename: tryorcha-com-directory-sync-api-openapi.yml
  format: yaml
  label: Orcha Directory sync API
  slug: tryorcha-com-directory-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-directory-sync-api-openapi.yml
- filename: tryorcha-com-feedback-api-openapi.yml
  format: yaml
  label: Orcha Feedback API
  slug: tryorcha-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-feedback-api-openapi.yml
- filename: tryorcha-com-files-api-openapi.yml
  format: yaml
  label: Orcha Files API
  slug: tryorcha-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-files-api-openapi.yml
- filename: tryorcha-com-filesystem-api-openapi.yml
  format: yaml
  label: Orcha Filesystem API
  slug: tryorcha-com-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-filesystem-api-openapi.yml
- filename: tryorcha-com-folders-api-openapi.yml
  format: yaml
  label: Orcha Folders API
  slug: tryorcha-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-folders-api-openapi.yml
- filename: tryorcha-com-ingestion-api-openapi.yml
  format: yaml
  label: Orcha Ingestion API
  slug: tryorcha-com-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-ingestion-api-openapi.yml
- filename: tryorcha-com-memories-api-openapi.yml
  format: yaml
  label: Orcha Memories API
  slug: tryorcha-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-memories-api-openapi.yml
- filename: tryorcha-com-retrieval-api-openapi.yml
  format: yaml
  label: Orcha Retrieval API
  slug: tryorcha-com-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-retrieval-api-openapi.yml
- filename: tryorcha-com-structured-databases-api-openapi.yml
  format: yaml
  label: Orcha Structured databases API
  slug: tryorcha-com-structured-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-structured-databases-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: tryorcha.com
  spf: true
hosts:
- cert_expires: Feb 23 23:12:36 2027 GMT
  host: tryorcha.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Orcha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orcha, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Orcha
provider_slug: tryorcha-com
slug: tryorcha-com-domain-security
source_filename: tryorcha-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryorcha.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:12:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tryorcha.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryorcha-com/security/tryorcha-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Knowledge
- Collaboration
- Platform
- Context
---
