---
api_specs:
- filename: jockeyvc-com-address-api-openapi.yml
  format: yaml
  label: Jockey Delivery Address API
  slug: jockeyvc-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-address-api-openapi.yml
- filename: jockeyvc-com-checkout-api-openapi.yml
  format: yaml
  label: Jockey Delivery Checkout API
  slug: jockeyvc-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-checkout-api-openapi.yml
- filename: jockeyvc-com-delivery-api-openapi.yml
  format: yaml
  label: Jockey Delivery Delivery API
  slug: jockeyvc-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-delivery-api-openapi.yml
- filename: jockeyvc-com-mcp-api-openapi.yml
  format: yaml
  label: Jockey Delivery MCP API
  slug: jockeyvc-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-mcp-api-openapi.yml
- filename: jockeyvc-com-orders-api-openapi.yml
  format: yaml
  label: Jockey Delivery Orders API
  slug: jockeyvc-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-orders-api-openapi.yml
- filename: jockeyvc-com-products-api-openapi.yml
  format: yaml
  label: Jockey Delivery Products API
  slug: jockeyvc-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-products-api-openapi.yml
- filename: jockeyvc-com-search-api-openapi.yml
  format: yaml
  label: Jockey Delivery Search API
  slug: jockeyvc-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-search-api-openapi.yml
- filename: jockeyvc-com-well-known-api-openapi.yml
  format: yaml
  label: Jockey Delivery .well Known API
  slug: jockeyvc-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jockeyvc.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 16:21:42 2027 GMT
  host: delivery.jockeyvc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jockey Delivery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jockey Delivery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Jockey Delivery
provider_slug: jockeyvc-com
slug: jockeyvc-com-domain-security
source_filename: jockeyvc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delivery.jockeyvc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:21:42 2027 GMT\n  hsts: null\ndomains:\n- domain: jockeyvc.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jockeyvc-com/security/jockeyvc-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Delivery
- E-Commerce
- Local Services
- Same-Day Delivery
- San Antonio
---
