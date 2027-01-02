---
api_specs:
- filename: sentrydock-com-account-api-openapi.yml
  format: yaml
  label: SentryDock Account API
  slug: sentrydock-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-account-api-openapi.yml
- filename: sentrydock-com-alerts-api-openapi.yml
  format: yaml
  label: SentryDock Alerts API
  slug: sentrydock-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-alerts-api-openapi.yml
- filename: sentrydock-com-api-docs-md-api-openapi.yml
  format: yaml
  label: SentryDock Api Docs.md API
  slug: sentrydock-com-api-docs-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-api-docs-md-api-openapi.yml
- filename: sentrydock-com-delivery-api-openapi.yml
  format: yaml
  label: SentryDock Delivery API
  slug: sentrydock-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-delivery-api-openapi.yml
- filename: sentrydock-com-mcp-api-openapi.yml
  format: yaml
  label: SentryDock MCP API
  slug: sentrydock-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-mcp-api-openapi.yml
- filename: sentrydock-com-monitors-api-openapi.yml
  format: yaml
  label: SentryDock Monitors API
  slug: sentrydock-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-monitors-api-openapi.yml
- filename: sentrydock-com-news-api-openapi.yml
  format: yaml
  label: SentryDock News API
  slug: sentrydock-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-news-api-openapi.yml
- filename: sentrydock-com-usage-api-openapi.yml
  format: yaml
  label: SentryDock Usage API
  slug: sentrydock-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-usage-api-openapi.yml
- filename: sentrydock-com-well-known-api-openapi.yml
  format: yaml
  label: SentryDock .well Known API
  slug: sentrydock-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sentrydock.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Jan 18 21:43:41 2027 GMT
  host: sentrydock.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 18 21:43:41 2027 GMT
  host: www.sentrydock.com
  hsts: true
  hsts_max_age: 63072000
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
name: SentryDock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SentryDock, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SentryDock
provider_slug: sentrydock-com
slug: sentrydock-com-domain-security
source_filename: sentrydock-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentrydock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.sentrydock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sentrydock.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentrydock-com/security/sentrydock-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Alerts
- News
- Multilingual
---
