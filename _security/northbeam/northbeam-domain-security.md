---
api_specs:
- filename: northbeam-attribution-models-api-openapi.yml
  format: yaml
  label: Northbeam Attribution Models API
  slug: northbeam-attribution-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-attribution-models-api-openapi.yml
- filename: northbeam-breakdowns-api-openapi.yml
  format: yaml
  label: Northbeam Breakdowns API
  slug: northbeam-breakdowns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-breakdowns-api-openapi.yml
- filename: northbeam-data-export-api-openapi.yml
  format: yaml
  label: Northbeam Data Export API
  slug: northbeam-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-data-export-api-openapi.yml
- filename: northbeam-metrics-api-openapi.yml
  format: yaml
  label: Northbeam Metrics API
  slug: northbeam-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-metrics-api-openapi.yml
- filename: northbeam-orders-api-openapi.yml
  format: yaml
  label: Northbeam Orders API
  slug: northbeam-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-orders-api-openapi.yml
- filename: northbeam-spend-api-openapi.yml
  format: yaml
  label: Northbeam Spend API
  slug: northbeam-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-spend-api-openapi.yml
- filename: northbeam-spend-hourly-api-openapi.yml
  format: yaml
  label: Northbeam Spend Hourly API
  slug: northbeam-spend-hourly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northbeam/openapi/northbeam-spend-hourly-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: northbeam.io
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
hosts:
- cert_expires: Jan 27 05:56:32 2027 GMT
  host: www.northbeam.io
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
- cert_expires: Feb 19 03:54:23 2027 GMT
  host: docs.northbeam.io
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
- cert_expires: Feb 17 17:51:11 2027 GMT
  host: mcp.northbeam.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Northbeam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Northbeam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Northbeam
provider_slug: northbeam
slug: northbeam-domain-security
source_filename: northbeam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.northbeam.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:56:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.northbeam.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:54:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.northbeam.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:51:11 2027 GMT\n  hsts: null\ndomains:\n- domain: northbeam.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/northbeam/security/northbeam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing Attribution
- Multi-Touch Attribution
- E-Commerce
- ROAS
- Media Mix Modeling
- Creative Analytics
- Performance Marketing
- Advertising
- Marketing Analytics
- Agents
- Attribution
---
