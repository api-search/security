---
api_specs:
- filename: smklog-com-operations-api-openapi.yml
  format: yaml
  label: SMKlog Operations API
  slug: smklog-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-operations-api-openapi.yml
- filename: smklog-com-dimensional-weight-api-openapi.yml
  format: yaml
  label: SMKlog Dimensional Weight API
  slug: smklog-com-dimensional-weight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-dimensional-weight-api-openapi.yml
- filename: smklog-com-holiday-shipping-api-openapi.yml
  format: yaml
  label: SMKlog Holiday Shipping API
  slug: smklog-com-holiday-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-holiday-shipping-api-openapi.yml
- filename: smklog-com-payments-api-openapi.yml
  format: yaml
  label: SMKlog Payments API
  slug: smklog-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-payments-api-openapi.yml
- filename: smklog-com-price-index-api-openapi.yml
  format: yaml
  label: SMKlog Price Index API
  slug: smklog-com-price-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-price-index-api-openapi.yml
- filename: smklog-com-refunds-api-openapi.yml
  format: yaml
  label: SMKlog Refunds API
  slug: smklog-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-refunds-api-openapi.yml
- filename: smklog-com-shipping-rates-api-openapi.yml
  format: yaml
  label: SMKlog Shipping Rates API
  slug: smklog-com-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-shipping-rates-api-openapi.yml
- filename: smklog-com-shipping-restrictions-api-openapi.yml
  format: yaml
  label: SMKlog Shipping Restrictions API
  slug: smklog-com-shipping-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-shipping-restrictions-api-openapi.yml
- filename: smklog-com-tracking-api-openapi.yml
  format: yaml
  label: SMKlog Tracking API
  slug: smklog-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-tracking-api-openapi.yml
- filename: smklog-com-webhooks-api-openapi.yml
  format: yaml
  label: SMKlog Webhooks API
  slug: smklog-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: quote-api.smklog.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: smklog.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 05:56:18 2027 GMT
  host: smklog.com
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
- cert_expires: Feb 16 11:01:49 2027 GMT
  host: quote-api.smklog.com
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
name: SMKlog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMKlog, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SMKlog
provider_slug: smklog-com
slug: smklog-com-domain-security
source_filename: smklog-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smklog.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 05:56:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: quote-api.smklog.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:01:49 2027 GMT\n  hsts: false\ndomains:\n- domain: smklog.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: quote-api.smklog.com\n   \
  \   alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/smklog-com/security/smklog-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Shipping
- Logistics
- Parcel Shipping
- Shipping Rates
- Shipping Labels
- E-Commerce
- Agents
- MCP
- A2A
---
