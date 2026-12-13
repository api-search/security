---
api_specs:
- filename: zestio-de-openapi-generated.yml
  format: yaml
  label: Zestio API
  slug: zestio-de-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zestio-de/openapi/_ae-authored/zestio-de-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zestio.de
  spf: true
hosts:
- cert_expires: Jan 25 17:08:42 2027 GMT
  host: zestio.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zestio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zestio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zestio
provider_slug: zestio-de
slug: zestio-de-domain-security
source_filename: zestio-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zestio.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zestio.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zestio-de/security/zestio-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Artificial Intelligence
- Media
- Virtual Staging
- Marketing
---
