---
api_specs:
- filename: shippeo-eta-and-status-api-openapi.yml
  format: yaml
  label: Shippeo ETA and Status API
  slug: shippeo-eta-and-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippeo/openapi/shippeo-eta-and-status-api-openapi.yml
- filename: shippeo-event-subscriptions-api-openapi.yml
  format: yaml
  label: Shippeo Event Subscriptions API
  slug: shippeo-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippeo/openapi/shippeo-event-subscriptions-api-openapi.yml
- filename: shippeo-positions-api-openapi.yml
  format: yaml
  label: Shippeo Positions API
  slug: shippeo-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippeo/openapi/shippeo-positions-api-openapi.yml
- filename: shippeo-transport-orders-api-openapi.yml
  format: yaml
  label: Shippeo Transport Orders API
  slug: shippeo-transport-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippeo/openapi/shippeo-transport-orders-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: shippeo.com
  spf: true
hosts:
- cert_expires: Jan 27 14:20:13 2027 GMT
  host: www.shippeo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 18:50:06 2027 GMT
  host: developers.shippeo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 09:49:26 2027 GMT
  host: api.shippeo.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shippeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shippeo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shippeo
provider_slug: shippeo
slug: shippeo-domain-security
source_filename: shippeo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shippeo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:20:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.shippeo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:50:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shippeo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:49:26 2027 GMT\n  hsts: null\ndomains:\n- domain: shippeo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shippeo/security/shippeo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Supply Chain
- Transportation Visibility
- Real-Time Visibility
- Logistics
- Shipment Tracking
- ETA
- Freight
- Supply Chain Visibility
- Software-as-a-Service
---
