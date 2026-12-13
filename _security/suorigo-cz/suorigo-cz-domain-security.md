---
api_specs:
- filename: suorigo-cz-openapi-generated.yml
  format: yaml
  label: Suorigo API
  slug: suorigo-cz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suorigo-cz/openapi/_ae-authored/suorigo-cz-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: suorigo.cz
  spf: true
hosts:
- cert_expires: Jan 24 21:47:36 2027 GMT
  host: suorigo.cz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Suorigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suorigo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Suorigo
provider_slug: suorigo-cz
slug: suorigo-cz-domain-security
source_filename: suorigo-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suorigo.cz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:47:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: suorigo.cz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suorigo-cz/security/suorigo-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Custom Apparel
- Print on Demand
- Czech Republic
- Small‑Batch
---
