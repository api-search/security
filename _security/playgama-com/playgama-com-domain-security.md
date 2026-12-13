---
api_specs:
- filename: playgama-com-openapi-generated.yml
  format: yaml
  label: Playgama API
  slug: playgama-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playgama-com/openapi/_ae-authored/playgama-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: playgama.com
  spf: true
hosts:
- cert_expires: Feb  4 00:41:47 2027 GMT
  host: playgama.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Playgama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playgama, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Playgama
provider_slug: playgama-com
slug: playgama-com-domain-security
source_filename: playgama-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playgama.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:41:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: playgama.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playgama-com/security/playgama-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Web Games
- SDK
- Advertising
- Developer Platform
---
