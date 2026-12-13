---
api_specs:
- filename: visor-vin-dealers-api-openapi.yml
  format: yaml
  label: Visor Dealers API
  slug: visor-vin-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-dealers-api-openapi.yml
- filename: visor-vin-inventory-api-openapi.yml
  format: yaml
  label: Visor Inventory API
  slug: visor-vin-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-inventory-api-openapi.yml
- filename: visor-vin-search-api-openapi.yml
  format: yaml
  label: Visor Search API
  slug: visor-vin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-search-api-openapi.yml
- filename: visor-vin-specs-api-openapi.yml
  format: yaml
  label: Visor Specs API
  slug: visor-vin-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-specs-api-openapi.yml
- filename: visor-vin-usage-api-openapi.yml
  format: yaml
  label: Visor Usage API
  slug: visor-vin-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: visor.vin
  spf: true
hosts:
- cert_expires: Feb 25 19:05:41 2027 GMT
  host: visor.vin
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Visor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Visor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Visor
provider_slug: visor-vin
slug: visor-vin-domain-security
source_filename: visor-vin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: visor.vin\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:05:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: visor.vin\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/visor-vin/security/visor-vin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Car Search
- Marketplace
- Data API
- Vehicle Listings
---
