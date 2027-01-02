---
api_specs:
- filename: cohesive-openapi-generated.yml
  format: yaml
  label: Cohesive API
  slug: cohesive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohesive/openapi/_ae-authored/cohesive-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: getcohesiveai.com
  spf: false
hosts:
- cert_expires: Mar  8 05:00:26 2027 GMT
  host: getcohesiveai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cohesive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cohesive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Cohesive
provider_slug: cohesive
slug: cohesive-domain-security
source_filename: cohesive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getcohesiveai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:00:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getcohesiveai.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cohesive/security/cohesive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Sales
- Lead Management
- Local Business
---
