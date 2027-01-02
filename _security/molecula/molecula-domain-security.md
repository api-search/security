---
api_specs:
- filename: molecula-openapi-generated.yml
  format: yaml
  label: Molecula API
  slug: molecula-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molecula/openapi/_ae-authored/molecula-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: circuit.ai
  spf: true
hosts:
- cert_expires: Jan 29 12:33:46 2027 GMT
  host: www.circuit.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Molecula Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Molecula, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Molecula
provider_slug: molecula
slug: molecula-domain-security
source_filename: molecula-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.circuit.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: circuit.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/molecula/security/molecula-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
