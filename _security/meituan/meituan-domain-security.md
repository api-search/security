---
api_specs:
- filename: meituan-openapi-generated.yml
  format: yaml
  label: Meituan API
  slug: meituan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meituan/openapi/_ae-authored/meituan-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: meituan.com
  spf: true
hosts:
- host: meituan.com
  https: false
- cert_expires: Apr 15 02:20:06 2027 GMT
  host: developer.meituan.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Meituan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meituan, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Meituan
provider_slug: meituan
slug: meituan-domain-security
source_filename: meituan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meituan.com\n  https: false\n- host: developer.meituan.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 15 02:20:06 2027 GMT\n  hsts: false\ndomains:\n- domain: meituan.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meituan/security/meituan-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Technology
- Food Delivery
- Local Services
- E-Commerce
- Super App
- Logistics
- China
- Restaurant
---
