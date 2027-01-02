---
api_specs:
- filename: isoquant-openapi-generated.yml
  format: yaml
  label: Isoquant API
  slug: isoquant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isoquant/openapi/_ae-authored/isoquant-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: isoquant.ai
  spf: true
hosts:
- cert_expires: Feb  2 05:32:31 2027 GMT
  host: isoquant.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Isoquant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Isoquant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Isoquant
provider_slug: isoquant
slug: isoquant-domain-security
source_filename: isoquant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isoquant.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:32:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: isoquant.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isoquant/security/isoquant-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
