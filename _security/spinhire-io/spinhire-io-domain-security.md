---
api_specs:
- filename: spinhire-io-openapi.json
  format: json
  label: SpinHire API
  slug: spinhire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinhire-io/openapi/spinhire-io-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spinhire.io
  spf: true
hosts:
- cert_expires: Feb 10 13:24:11 2027 GMT
  host: spinhire.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpinHire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpinHire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SpinHire
provider_slug: spinhire-io
slug: spinhire-io-domain-security
source_filename: spinhire-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spinhire.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:24:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spinhire.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spinhire-io/security/spinhire-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- iGaming
- Recruiting
- Job
- Casinos
- Betting
---
