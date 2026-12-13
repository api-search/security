---
api_specs:
- filename: jourtempo-openapi.yml
  format: yaml
  label: Tempo Colour API
  slug: tempo-colour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jourtempo/openapi/jourtempo-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: jourtempo.fr
  spf: true
hosts:
- cert_expires: Jan 13 07:43:56 2027 GMT
  host: jourtempo.fr
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jour Tempo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jour Tempo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Jour Tempo
provider_slug: jourtempo
slug: jourtempo-domain-security
source_filename: jourtempo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jourtempo.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 07:43:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: jourtempo.fr\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jourtempo/security/jourtempo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Energy
- France
- Electricity
- Open Data
---
