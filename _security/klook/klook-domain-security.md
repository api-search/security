---
api_specs:
- filename: klook-availability-api-openapi.yml
  format: yaml
  label: Klook Availability API
  slug: klook-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-availability-api-openapi.yml
- filename: klook-bookings-api-openapi.yml
  format: yaml
  label: Klook Bookings API
  slug: klook-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-bookings-api-openapi.yml
- filename: klook-products-api-openapi.yml
  format: yaml
  label: Klook Products API
  slug: klook-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-products-api-openapi.yml
- filename: klook-supplier-api-openapi.yml
  format: yaml
  label: Klook Supplier API
  slug: klook-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-supplier-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: klook.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: gitbook.io
  spf: true
hosts:
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: www.klook.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: klook.gitbook.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Klook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klook, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Klook
provider_slug: klook
slug: klook-domain-security
source_filename: klook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.klook.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: null\n- host: klook.gitbook.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: klook.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klook/security/klook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Travel
- Tours and Activities
- Booking
- Experience
- Distribution
- OCTO
- Hospitality
---
