---
api_specs:
- filename: portravo-com-metros-api-openapi.yml
  format: yaml
  label: Portravo Metros API
  slug: portravo-com-metros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portravo-com/openapi/portravo-com-metros-api-openapi.yml
- filename: portravo-com-projects-api-openapi.yml
  format: yaml
  label: Portravo Projects API
  slug: portravo-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portravo-com/openapi/portravo-com-projects-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-21'
    index:
    - alpn:
      - h2
      target: portravo.com
    published: true
  dnssec: true
  domain: portravo.com
  spf: true
hosts:
- cert_expires: Jan  7 21:19:51 2027 GMT
  host: portravo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Portravo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portravo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Portravo
provider_slug: portravo-com
slug: portravo-com-domain-security
source_filename: portravo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portravo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 21:19:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: portravo.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: true\n    index:\n    - target: portravo.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/portravo-com/security/portravo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Construction
- Estimating
- Software-as-a-Service
- Contractors
---
