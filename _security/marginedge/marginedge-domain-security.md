---
api_specs:
- filename: marginedge-categories-api-openapi.yml
  format: yaml
  label: MarginEdge Categories API
  slug: marginedge-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginedge/openapi/marginedge-categories-api-openapi.yml
- filename: marginedge-orders-api-openapi.yml
  format: yaml
  label: MarginEdge Orders API
  slug: marginedge-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginedge/openapi/marginedge-orders-api-openapi.yml
- filename: marginedge-products-api-openapi.yml
  format: yaml
  label: MarginEdge Products API
  slug: marginedge-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginedge/openapi/marginedge-products-api-openapi.yml
- filename: marginedge-restaurant-units-api-openapi.yml
  format: yaml
  label: MarginEdge Restaurant Units API
  slug: marginedge-restaurant-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginedge/openapi/marginedge-restaurant-units-api-openapi.yml
- filename: marginedge-vendors-api-openapi.yml
  format: yaml
  label: MarginEdge Vendors API
  slug: marginedge-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginedge/openapi/marginedge-vendors-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: marginedge.com
  spf: true
hosts:
- cert_expires: Feb 19 09:57:51 2027 GMT
  host: www.marginedge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 20 06:52:51 2027 GMT
  host: developer.marginedge.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 20 06:52:51 2027 GMT
  host: api.marginedge.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MarginEdge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarginEdge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MarginEdge
provider_slug: marginedge
slug: marginedge-domain-security
source_filename: marginedge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.marginedge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:57:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.marginedge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 06:52:51 2027 GMT\n  hsts: false\n- host: api.marginedge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 06:52:51 2027 GMT\n  hsts: null\ndomains:\n- domain: marginedge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marginedge/security/marginedge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Back Office
- Invoices
- Inventory
- Accounting
- Reporting
---
