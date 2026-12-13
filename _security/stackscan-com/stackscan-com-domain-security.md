---
api_specs:
- filename: stackscan-com-openapi.yml
  format: yaml
  label: StackScan API
  slug: stackscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscan-com/openapi/stackscan-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: stackscan.com
  spf: true
hosts:
- cert_expires: Jan 12 06:31:19 2027 GMT
  host: www.stackscan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StackScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StackScan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StackScan
provider_slug: stackscan-com
slug: stackscan-com-domain-security
source_filename: stackscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stackscan.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 06:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stackscan.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackscan-com/security/stackscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Technographics
- Lead Generation
- Data Enrichment
- E-Commerce
- Sales Intelligence
---
