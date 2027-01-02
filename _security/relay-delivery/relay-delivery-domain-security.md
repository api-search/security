---
api_specs:
- filename: relay-delivery-openapi-generated.yml
  format: yaml
  label: Relay Delivery API
  slug: relay-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relay-delivery/openapi/_ae-authored/relay-delivery-openapi-generated.yml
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
  domain: relay.delivery
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 09:32:46 2027 GMT
  host: relay.delivery
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Relay Delivery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relay Delivery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Relay Delivery
provider_slug: relay-delivery
slug: relay-delivery-domain-security
source_filename: relay-delivery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relay.delivery\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:32:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: relay.delivery\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relay-delivery/security/relay-delivery-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Logistics
- Shipping
- E-Commerce
---
