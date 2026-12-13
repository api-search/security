---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: techpool.tech
  spf: true
hosts:
- cert_expires: Jun  5 06:55:57 2027 GMT
  host: techpool.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Techpool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Techpool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Techpool
provider_slug: techpool-tech
slug: techpool-tech-domain-security
source_filename: techpool-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: techpool.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 06:55:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: techpool.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/techpool-tech/security/techpool-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Operations
- Scheduling
- Invoicing
- Artificial Intelligence
- Software-as-a-Service
---
