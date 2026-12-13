---
api_specs:
- filename: elivaas-openapi-generated.yml
  format: yaml
  label: Elivaas API
  slug: elivaas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elivaas/openapi/_ae-authored/elivaas-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: elivaas.com
  spf: true
hosts:
- cert_expires: Jan  2 16:15:26 2027 GMT
  host: www.elivaas.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elivaas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elivaas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Elivaas
provider_slug: elivaas
slug: elivaas-domain-security
source_filename: elivaas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elivaas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 16:15:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: elivaas.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elivaas/security/elivaas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Vacation Rentals
- Luxury
- India
- Travel
---
