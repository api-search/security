---
api_specs:
- filename: rubin-trade-openapi-generated.yml
  format: yaml
  label: Rubin API
  slug: rubin-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubin-trade/openapi/_ae-authored/rubin-trade-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: rubin.trade
  spf: true
hosts:
- cert_expires: Jan  6 11:10:48 2027 GMT
  host: rubin.trade
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rubin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rubin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Rubin
provider_slug: rubin-trade
slug: rubin-trade-domain-security
source_filename: rubin-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rubin.trade\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 11:10:48 2027 GMT\n  hsts: false\ndomains:\n- domain: rubin.trade\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rubin-trade/security/rubin-trade-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Decentralized Exchange
- Crypto Futures
- Spot Trading
- Trading API
- Market Making
---
