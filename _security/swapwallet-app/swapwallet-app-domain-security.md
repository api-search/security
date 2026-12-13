---
api_specs:
- filename: swapwallet-app-default-api-openapi.yml
  format: yaml
  label: SwapWallet بازار API
  slug: swapwallet-app-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapwallet-app/openapi/swapwallet-app-default-api-openapi.yml
- filename: swapwallet-app-examples-api-openapi.yml
  format: yaml
  label: SwapWallet Examples API
  slug: swapwallet-app-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapwallet-app/openapi/swapwallet-app-examples-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: swapwallet.app
  spf: true
hosts:
- cert_expires: Jan 16 03:13:44 2027 GMT
  host: swapwallet.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SwapWallet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SwapWallet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SwapWallet
provider_slug: swapwallet-app
slug: swapwallet-app-domain-security
source_filename: swapwallet-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swapwallet.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 03:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swapwallet.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swapwallet-app/security/swapwallet-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags: []
---
