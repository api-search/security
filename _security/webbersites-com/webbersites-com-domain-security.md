---
api_specs:
- filename: webbersites-com-api-openapi.json
  format: json
  label: WebberSites x402 Data API API
  slug: webbersites-x402-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webbersites-com/openapi/_original/webbersites-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: webbersites.com
  spf: false
hosts:
- cert_expires: Jan 30 11:55:01 2027 GMT
  host: webbersites.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: webbersites-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for webbersites-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: webbersites-com
provider_slug: webbersites-com
slug: webbersites-com-domain-security
source_filename: webbersites-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webbersites.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 30 11:55:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webbersites.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webbersites-com/security/webbersites-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
---
