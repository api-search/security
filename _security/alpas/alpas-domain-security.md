---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: alpas.ai
  spf: true
hosts:
- cert_expires: Mar  4 15:29:26 2027 GMT
  host: alpas.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alpas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alpas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Alpas
provider_slug: alpas
slug: alpas-domain-security
source_filename: alpas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alpas.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:29:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: alpas.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alpas/security/alpas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Procurement
- Strategic Sourcing
- Supplier Search
- Artificial Intelligence
- Supply Chain
- Spend Analysis
---
