---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: flow.space
  spf: true
hosts:
- cert_expires: Mar  1 04:24:49 2027 GMT
  host: flow.space
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flowspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flowspace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Flowspace
provider_slug: flowspace
slug: flowspace-domain-security
source_filename: flowspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flow.space\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 04:24:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flow.space\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowspace/security/flowspace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fulfillment
- Ecommerce
- Logistics
- Warehousing
- Inventory Management
- Order Management
- Supply Chain
---
