---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: gruvi.io
  spf: true
hosts:
- cert_expires: Feb  4 20:24:37 2027 GMT
  host: www.gruvi.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gruvi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gruvi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gruvi
provider_slug: gruvi
slug: gruvi-domain-security
source_filename: gruvi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gruvi.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:24:37 2027 GMT\n  hsts: false\ndomains:\n- domain: gruvi.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gruvi/security/gruvi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Help Desk
- Customer Service
- Software-as-a-Service
- Automation
- Company
---
