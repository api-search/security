---
api_specs:
- filename: fahaliai-com-agent-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Agent API
  slug: fahaliai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-agent-api-openapi.yml
- filename: fahaliai-com-alerts-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Alerts API
  slug: fahaliai-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-alerts-api-openapi.yml
- filename: fahaliai-com-billing-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Billing API
  slug: fahaliai-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-billing-api-openapi.yml
- filename: fahaliai-com-case-studies-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Case Studies API
  slug: fahaliai-com-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-case-studies-api-openapi.yml
- filename: fahaliai-com-engines-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Engines API
  slug: fahaliai-com-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-engines-api-openapi.yml
- filename: fahaliai-com-institutional-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Institutional API
  slug: fahaliai-com-institutional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-institutional-api-openapi.yml
- filename: fahaliai-com-market-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Market API
  slug: fahaliai-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-market-api-openapi.yml
- filename: fahaliai-com-public-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Public API
  slug: fahaliai-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-public-api-openapi.yml
- filename: fahaliai-com-track-record-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Track Record API
  slug: fahaliai-com-track-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-track-record-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fahaliai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  6 06:19:13 2027 GMT
  host: fahaliai.com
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
- cert_expires: Mar  6 06:19:13 2027 GMT
  host: app.fahaliai.com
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
name: Fahali Enterprise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fahali Enterprise, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fahali Enterprise
provider_slug: fahaliai-com
slug: fahaliai-com-domain-security
source_filename: fahaliai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fahaliai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:19:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.fahaliai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:19:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fahaliai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fahaliai-com/security/fahaliai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Risk Intelligence
- Family Offices
- Portfolio Management
- Market Data
---
