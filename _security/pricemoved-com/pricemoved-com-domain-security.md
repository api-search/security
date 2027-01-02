---
api_specs:
- filename: pricemoved-com-health-api-openapi.yml
  format: yaml
  label: PriceMoved Health API
  slug: pricemoved-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-health-api-openapi.yml
- filename: pricemoved-com-mcp-api-openapi.yml
  format: yaml
  label: PriceMoved MCP API
  slug: pricemoved-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-mcp-api-openapi.yml
- filename: pricemoved-com-product-api-openapi.yml
  format: yaml
  label: PriceMoved Product API
  slug: pricemoved-com-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-product-api-openapi.yml
- filename: pricemoved-com-robots-check-api-openapi.yml
  format: yaml
  label: PriceMoved Robots Check API
  slug: pricemoved-com-robots-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-robots-check-api-openapi.yml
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
  domain: pricemoved.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 16:25:15 2027 GMT
  host: pricemoved.com
  hsts: true
  hsts_max_age: 15552000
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
name: PriceMoved Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PriceMoved, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PriceMoved
provider_slug: pricemoved-com
slug: pricemoved-com-domain-security
source_filename: pricemoved-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pricemoved.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 16:25:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pricemoved.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pricemoved-com/security/pricemoved-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Pricing
- Monitoring
- Software-as-a-Service
- Competitor Analysis
- Automation
---
