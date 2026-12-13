---
api_specs:
- filename: sendle-orders-api-openapi.yml
  format: yaml
  label: Sendle Orders API
  slug: sendle-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-orders-api-openapi.yml
- filename: sendle-products-api-openapi.yml
  format: yaml
  label: Sendle Products & Quoting API
  slug: sendle-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-products-api-openapi.yml
- filename: sendle-tracking-api-openapi.yml
  format: yaml
  label: Sendle Tracking API
  slug: sendle-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-tracking-api-openapi.yml
- filename: sendle-manifests-api-openapi.yml
  format: yaml
  label: Sendle Shipping Manifests API
  slug: sendle-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-manifests-api-openapi.yml
- filename: sendle-utility-api-openapi.yml
  format: yaml
  label: Sendle Utility API
  slug: sendle-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendle/openapi/sendle-utility-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: sendle.com
  spf: true
hosts:
- cert_expires: Jan 20 00:20:29 2027 GMT
  host: www.sendle.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: api.sendle.com
  https: false
- host: sandbox.sendle.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sendle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendle, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sendle
provider_slug: sendle
slug: sendle-domain-security
source_filename: sendle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sendle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 00:20:29 2027 GMT\n  hsts: false\n- host: api.sendle.com\n  https: false\n- host: sandbox.sendle.com\n  https: false\ndomains:\n- domain: sendle.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendle/security/sendle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Shipping
- Logistics
- Last Mile Delivery
- Parcel
- E-Commerce
- Carbon Neutral
- Small Business
- Australia
- United States
- Canada
---
