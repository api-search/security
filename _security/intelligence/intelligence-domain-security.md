---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: intelligence.ai
  spf: true
hosts:
- cert_expires: Feb 23 18:12:10 2027 GMT
  host: www.intelligence.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intelligence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Intelligence
provider_slug: intelligence
slug: intelligence-domain-security
source_filename: intelligence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intelligence.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:12:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: intelligence.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intelligence/security/intelligence-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Platform
- Content Generation
- Marketplace
- Developer Tools
---
