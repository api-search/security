---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: standby.design
  spf: true
hosts:
- cert_expires: Feb  4 18:54:43 2027 GMT
  host: standby.design
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: standby.design Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for standby.design, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: standby.design
provider_slug: standby-design
slug: standby-design-domain-security
source_filename: standby-design-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: standby.design\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:54:43 2027 GMT\n  hsts: false\ndomains:\n- domain: standby.design\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/standby-design/security/standby-design-domain-security.yml
summary_line: TLSv1.3
tags:
- Design
- Tools
- Artificial Intelligence
- Systems Thinking
- Open Source
---
