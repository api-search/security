---
api_specs:
- filename: first-openapi-generated.yml
  format: yaml
  label: FIRST Delivery API
  slug: first-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/first/openapi/_ae-authored/first-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: firstdelivery.com
  spf: true
hosts:
- cert_expires: May 14 23:59:59 2027 GMT
  host: firstdelivery.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FIRST Delivery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FIRST Delivery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FIRST Delivery
provider_slug: first
slug: first-domain-security
source_filename: first-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firstdelivery.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: firstdelivery.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/first/security/first-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Delivery
- Software
- Restaurant
- Logistics
- Software-as-a-Service
---
