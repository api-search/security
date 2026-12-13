---
api_specs:
- filename: swoop-checkout-sessions-api-openapi.yml
  format: yaml
  label: Swoop Checkout sessions API
  slug: swoop-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-checkout-sessions-api-openapi.yml
- filename: swoop-customers-api-openapi.yml
  format: yaml
  label: Swoop Customers API
  slug: swoop-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-customers-api-openapi.yml
- filename: swoop-payments-api-openapi.yml
  format: yaml
  label: Swoop Payments API
  slug: swoop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-payments-api-openapi.yml
- filename: swoop-webhooks-api-openapi.yml
  format: yaml
  label: Swoop Webhooks API
  slug: swoop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: swoop.com.ng
  spf: true
hosts:
- cert_expires: Feb 23 09:00:26 2027 GMT
  host: www.swoop.com.ng
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swoop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Swoop
provider_slug: swoop
slug: swoop-domain-security
source_filename: swoop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swoop.com.ng\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:00:26 2027 GMT\n  hsts: false\ndomains:\n- domain: swoop.com.ng\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swoop/security/swoop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Food Delivery
- E-Commerce
- Payments
- Africa
- Nigeria
- Super App
- Mobile App
- Consumer
---
