---
api_specs:
- filename: ddx-io-buildfarm-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Buildfarm API
  slug: ddx-io-buildfarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-buildfarm-api-openapi.yml
- filename: ddx-io-calendars-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Calendars API
  slug: ddx-io-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-calendars-api-openapi.yml
- filename: ddx-io-code-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Code API
  slug: ddx-io-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-code-api-openapi.yml
- filename: ddx-io-commitfest-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Commitfest API
  slug: ddx-io-commitfest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-commitfest-api-openapi.yml
- filename: ddx-io-community-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Community API
  slug: ddx-io-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-community-api-openapi.yml
- filename: ddx-io-feeds-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Feeds API
  slug: ddx-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-feeds-api-openapi.yml
- filename: ddx-io-git-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Git API
  slug: ddx-io-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-git-api-openapi.yml
- filename: ddx-io-inbox-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Inbox API
  slug: ddx-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-inbox-api-openapi.yml
- filename: ddx-io-mail-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Mail API
  slug: ddx-io-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-mail-api-openapi.yml
- filename: ddx-io-messages-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Messages API
  slug: ddx-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-messages-api-openapi.yml
- filename: ddx-io-ops-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Ops API
  slug: ddx-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-ops-api-openapi.yml
- filename: ddx-io-search-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Search API
  slug: ddx-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-search-api-openapi.yml
- filename: ddx-io-graph-ql-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Graph QL API
  slug: ddx-io-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:admin@solnix.io"
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ddx.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 06:46:06 2027 GMT
  host: ddx.io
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
name: DDX for PostgreSQL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DDX for PostgreSQL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DDX for PostgreSQL
provider_slug: ddx-io
slug: ddx-io-domain-security
source_filename: ddx-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ddx.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:46:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ddx.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:admin@solnix.io\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ddx-io/security/ddx-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- PostgreSQL
- Mailing Lists
- Archives
- Search
- MCP
- GraphQL
- Open Source
- Developer Tools
- Code Intelligence
- Database
---
