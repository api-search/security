---
api_specs:
- filename: urlchart-openapi-generated.yml
  format: yaml
  label: UrlChart API
  slug: urlchart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlchart/openapi/_ae-authored/urlchart-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: urlchart.com
  spf: true
hosts:
- cert_expires: Feb 17 10:36:19 2027 GMT
  host: urlchart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UrlChart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UrlChart, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UrlChart
provider_slug: urlchart
slug: urlchart-domain-security
source_filename: urlchart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urlchart.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:36:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: urlchart.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urlchart/security/urlchart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Charts
- Image Generation
- PNG
- Legacy Migration
---
