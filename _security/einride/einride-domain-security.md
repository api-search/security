---
api_specs:
- filename: einride-bookingservice-api-openapi.yml
  format: yaml
  label: Einride BookingService API
  slug: einride-bookingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einride/openapi/einride-bookingservice-api-openapi.yml
- filename: einride-shipmentservice-api-openapi.yml
  format: yaml
  label: Einride ShipmentService API
  slug: einride-shipmentservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einride/openapi/einride-shipmentservice-api-openapi.yml
- filename: einride-authentication-service-api-openapi.yml
  format: yaml
  label: Einride Authentication Service API
  slug: einride-authentication-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einride/openapi/einride-authentication-service-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: einride.tech
  spf: true
hosts:
- cert_expires: Feb 21 01:37:05 2027 GMT
  host: www.einride.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 20 11:53:08 2027 GMT
  host: extend.saga.einride.tech
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 03:22:09 2027 GMT
  host: api.saga.einride.tech
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Einride Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Einride, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Einride
provider_slug: einride
slug: einride-domain-security
source_filename: einride-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.einride.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:37:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: extend.saga.einride.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:53:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.saga.einride.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:22:09 2027 GMT\n  hsts: null\ndomains:\n- domain: einride.tech\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/einride/security/einride-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sustainable Transport
- Freight
- Logistics
- Autonomous Vehicles
- Electric Vehicles
- Shipping
- gRPC
- Sweden
---
