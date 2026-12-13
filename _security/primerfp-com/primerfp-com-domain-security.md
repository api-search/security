---
api_specs:
- filename: primerfp-com-openapi-generated.yml
  format: yaml
  label: PrimeRFP API
  slug: primerfp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primerfp-com/openapi/_ae-authored/primerfp-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: primerfp.com
  spf: true
hosts:
- cert_expires: Dec 23 20:01:19 2026 GMT
  host: primerfp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PrimeRFP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrimeRFP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PrimeRFP
provider_slug: primerfp-com
slug: primerfp-com-domain-security
source_filename: primerfp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: primerfp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 23 20:01:19 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: primerfp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/primerfp-com/security/primerfp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Federal
- Intelligence
- Market Research
- Software-as-a-Service
- Analytics
---
