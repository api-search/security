---
api_specs:
- filename: shipvela-com-openapi-generated.yml
  format: yaml
  label: Shipvela API
  slug: shipvela-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipvela-com/openapi/_ae-authored/shipvela-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shipvela.com
  spf: true
hosts:
- cert_expires: Dec 28 21:42:08 2026 GMT
  host: shipvela.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shipvela Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shipvela, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shipvela
provider_slug: shipvela-com
slug: shipvela-com-domain-security
source_filename: shipvela-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipvela.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 21:42:08 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shipvela.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipvela-com/security/shipvela-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Website Builder
- Static Hosting
- Developer Tools
- Cloud Services
---
