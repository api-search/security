---
api_specs:
- filename: resistance-dog-v2-openapi-generated.yml
  format: yaml
  label: Resistance Tools v2 API
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resistance-dog/openapi/_ae-authored/resistance-dog-v2-openapi-generated.yml
- filename: resistance-dog-v3-openapi-generated.yml
  format: yaml
  label: Resistance Tools v3 API
  slug: v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resistance-dog/openapi/_ae-authored/resistance-dog-v3-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: resistance.dog
  spf: false
hosts:
- cert_expires: Jan 22 18:32:52 2027 GMT
  host: resistance.dog
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resistance Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resistance Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Resistance Tools
provider_slug: resistance-dog
slug: resistance-dog-domain-security
source_filename: resistance-dog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resistance.dog\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:32:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: resistance.dog\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resistance-dog/security/resistance-dog-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Decentralized
- Open Network
- Tools
- Community
- Privacy
---
