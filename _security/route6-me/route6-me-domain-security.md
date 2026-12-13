---
api_specs:
- filename: route6-me-openapi-generated.yml
  format: yaml
  label: Route6 API
  slug: route6-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/route6-me/openapi/_ae-authored/route6-me-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: route6.me
  spf: true
hosts:
- cert_expires: Feb  3 19:28:39 2027 GMT
  host: route6.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Route6 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Route6, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Route6
provider_slug: route6-me
slug: route6-me-domain-security
source_filename: route6-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: route6.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:28:39 2027 GMT\n  hsts: false\ndomains:\n- domain: route6.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/route6-me/security/route6-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Networking
- VPN
- Private Network
- Agents
---
