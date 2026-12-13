---
api_specs:
- filename: spothero-availability-api-openapi.yml
  format: yaml
  label: SpotHero Availability API
  slug: spothero-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spothero/openapi/spothero-availability-api-openapi.yml
- filename: spothero-facilities-api-openapi.yml
  format: yaml
  label: SpotHero Facilities API
  slug: spothero-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spothero/openapi/spothero-facilities-api-openapi.yml
- filename: spothero-rates-api-openapi.yml
  format: yaml
  label: SpotHero Rates API
  slug: spothero-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spothero/openapi/spothero-rates-api-openapi.yml
- filename: spothero-reservations-api-openapi.yml
  format: yaml
  label: SpotHero Reservations API
  slug: spothero-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spothero/openapi/spothero-reservations-api-openapi.yml
- filename: spothero-search-api-openapi.yml
  format: yaml
  label: SpotHero Search API
  slug: spothero-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spothero/openapi/spothero-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: spothero.com
  spf: true
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: spothero.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: api.spothero.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SpotHero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpotHero, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SpotHero
provider_slug: spothero
slug: spothero-domain-security
source_filename: spothero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spothero.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\n- host: api.spothero.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: spothero.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spothero/security/spothero-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Parking
- Mobility
- Transportation
- Navigation
- Reservations
---
