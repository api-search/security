---
api_specs:
- filename: combinely-openapi-generated.yml
  format: yaml
  label: Combinely API
  slug: combinely-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/combinely/openapi/_ae-authored/combinely-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: combinely.ai
  spf: true
hosts:
- cert_expires: Mar  1 04:09:40 2027 GMT
  host: combinely.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Combinely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Combinely, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Combinely
provider_slug: combinely
slug: combinely-domain-security
source_filename: combinely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: combinely.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 04:09:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: combinely.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/combinely/security/combinely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Fintech
- Company
---
