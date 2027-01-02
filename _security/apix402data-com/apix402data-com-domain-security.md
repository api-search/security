---
api_specs:
- filename: apix402data-com-census402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data census402 · Paid Intelligence API
  slug: apix402data-com-census402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-census402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-demand402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data demand402 · Paid Intelligence API
  slug: apix402data-com-demand402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-demand402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-discovery-api-openapi.yml
  format: yaml
  label: apix402data Discovery API
  slug: apix402data-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-discovery-api-openapi.yml
- filename: apix402data-com-gateway402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data gateway402 · Free Highway API
  slug: apix402data-com-gateway402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-gateway402-free-highway-api-openapi.yml
- filename: apix402data-com-intel402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data intel402 · Paid Intelligence API
  slug: apix402data-com-intel402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-intel402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-market-intelligence-api-openapi.yml
  format: yaml
  label: apix402data Market Intelligence API
  slug: apix402data-com-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-market-intelligence-api-openapi.yml
- filename: apix402data-com-pilot402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data pilot402 · Free Highway API
  slug: apix402data-com-pilot402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-pilot402-free-highway-api-openapi.yml
- filename: apix402data-com-root-api-openapi.yml
  format: yaml
  label: apix402data Root API
  slug: apix402data-com-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-root-api-openapi.yml
- filename: apix402data-com-routing-api-openapi.yml
  format: yaml
  label: apix402data Routing API
  slug: apix402data-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-routing-api-openapi.yml
- filename: apix402data-com-subscriptions-api-openapi.yml
  format: yaml
  label: apix402data Subscriptions API
  slug: apix402data-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-subscriptions-api-openapi.yml
- filename: apix402data-com-verify402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data verify402 · Free Highway API
  slug: apix402data-com-verify402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-verify402-free-highway-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apix402data.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 05:47:42 2027 GMT
  host: apix402data.com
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
name: apix402data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for apix402data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: apix402data
provider_slug: apix402data-com
slug: apix402data-com-domain-security
source_filename: apix402data-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apix402data.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:47:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apix402data.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apix402data-com/security/apix402data-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- x402
- HTTP 402
- MCP
- AI Agents
- Payments
- Stablecoins
- Market Intelligence
- API Discovery
---
