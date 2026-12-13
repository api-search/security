---
api_specs:
- filename: wattgap-com-energy-api-openapi.yml
  format: yaml
  label: WattGap Energy API
  slug: wattgap-com-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattgap-com/openapi/wattgap-com-energy-api-openapi.yml
- filename: wattgap-com-meta-api-openapi.yml
  format: yaml
  label: WattGap Meta API
  slug: wattgap-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattgap-com/openapi/wattgap-com-meta-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wattgap.com
  spf: true
hosts:
- cert_expires: Jan 10 07:05:37 2027 GMT
  host: wattgap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WattGap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WattGap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WattGap
provider_slug: wattgap-com
slug: wattgap-com-domain-security
source_filename: wattgap-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wattgap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 07:05:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wattgap.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wattgap-com/security/wattgap-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Homes
- Savings
- Rebate
---
