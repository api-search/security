---
api_specs:
- filename: racecalendar-app-app-api-openapi.yml
  format: yaml
  label: Race Calendar App API
  slug: racecalendar-app-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-app-api-openapi.yml
- filename: racecalendar-app-editorial-api-openapi.yml
  format: yaml
  label: Race Calendar Editorial API
  slug: racecalendar-app-editorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-editorial-api-openapi.yml
- filename: racecalendar-app-history-api-openapi.yml
  format: yaml
  label: Race Calendar History API
  slug: racecalendar-app-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-history-api-openapi.yml
- filename: racecalendar-app-mcp-api-openapi.yml
  format: yaml
  label: Race Calendar MCP API
  slug: racecalendar-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-mcp-api-openapi.yml
- filename: racecalendar-app-seasons-api-openapi.yml
  format: yaml
  label: Race Calendar Seasons API
  slug: racecalendar-app-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-seasons-api-openapi.yml
- filename: racecalendar-app-seo-index-api-openapi.yml
  format: yaml
  label: Race Calendar Seo Index API
  slug: racecalendar-app-seo-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-seo-index-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: racecalendar.app
    published: true
  dnssec: true
  dnssec_validated: true
  domain: racecalendar.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 17:30:30 2027 GMT
  host: racecalendar.app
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
- cert_expires: Jan 25 05:16:21 2027 GMT
  host: api.racecalendar.app
  hsts: false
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
name: Race Calendar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Race Calendar, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Race Calendar
provider_slug: racecalendar-app
slug: racecalendar-app-domain-security
source_filename: racecalendar-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: racecalendar.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.racecalendar.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:16:21 2027 GMT\n  hsts: false\ndomains:\n- domain: racecalendar.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: racecalendar.app\n\
  \      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/racecalendar-app/security/racecalendar-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- F1
- Schedule
- Mobile
---
