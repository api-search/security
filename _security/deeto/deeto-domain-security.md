---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: deeto.com
  spf: false
hosts:
- cert_expires: Feb 12 20:44:35 2027 GMT
  host: www.deeto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deeto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deeto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Deeto
provider_slug: deeto
slug: deeto-domain-security
source_filename: deeto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deeto.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:44:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: deeto.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deeto/security/deeto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Engagement
- Orchestration
- Marketing
- Sales
- Platform
---
