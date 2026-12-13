---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pptdepot.com
  spf: true
hosts:
- cert_expires: Jan 17 14:31:27 2027 GMT
  host: pptdepot.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PPT Depot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PPT Depot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PPT Depot
provider_slug: pptdepot-com
slug: pptdepot-com-domain-security
source_filename: pptdepot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pptdepot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:31:27 2027 GMT\n  hsts: false\ndomains:\n- domain: pptdepot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pptdepot-com/security/pptdepot-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PowerPoint Templates
- Management Consulting
- Investment Banking
- Slide Production Services
- Subscription Service
- Business Presentations
---
