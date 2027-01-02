---
api_specs:
- filename: fluentedi-compute-api-openapi.yml
  format: yaml
  label: FluentEDI Compute API
  slug: fluentedi-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-compute-api-openapi.yml
- filename: fluentedi-crypto-api-openapi.yml
  format: yaml
  label: FluentEDI Crypto API
  slug: fluentedi-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-crypto-api-openapi.yml
- filename: fluentedi-data-api-openapi.yml
  format: yaml
  label: FluentEDI Data API
  slug: fluentedi-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-data-api-openapi.yml
- filename: fluentedi-doc-api-openapi.yml
  format: yaml
  label: FluentEDI Doc API
  slug: fluentedi-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-doc-api-openapi.yml
- filename: fluentedi-edi-api-openapi.yml
  format: yaml
  label: FluentEDI Edi API
  slug: fluentedi-edi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-edi-api-openapi.yml
- filename: fluentedi-meta-api-openapi.yml
  format: yaml
  label: FluentEDI Meta API
  slug: fluentedi-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-meta-api-openapi.yml
- filename: fluentedi-schedule-api-openapi.yml
  format: yaml
  label: FluentEDI Schedule API
  slug: fluentedi-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-schedule-api-openapi.yml
- filename: fluentedi-text-api-openapi.yml
  format: yaml
  label: FluentEDI Text API
  slug: fluentedi-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-text-api-openapi.yml
- filename: fluentedi-time-api-openapi.yml
  format: yaml
  label: FluentEDI Time API
  slug: fluentedi-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-time-api-openapi.yml
- filename: fluentedi-web-api-openapi.yml
  format: yaml
  label: FluentEDI Web API
  slug: fluentedi-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentedi/openapi/fluentedi-web-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fluentedi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 21:37:30 2027 GMT
  host: www.fluentedi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 21:37:30 2027 GMT
  host: fluentedi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FluentEDI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FluentEDI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: FluentEDI
provider_slug: fluentedi
slug: fluentedi-domain-security
source_filename: fluentedi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fluentedi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:37:30 2027 GMT\n  hsts: null\n- host: fluentedi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:37:30 2027 GMT\n  hsts: null\ndomains:\n- domain: fluentedi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluentedi/security/fluentedi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- EDI
- X12
- Retail EDI
- AI Agents
- MCP
- Developer Tools
- JSON
- Cryptography
- Data Validation
- Supply Chain
---
