---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: mastercontrol.com
  spf: true
hosts:
- cert_expires: Jan 12 01:50:19 2027 GMT
  host: www.mastercontrol.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MasterControl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MasterControl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MasterControl
provider_slug: mastercontrolinc
slug: mastercontrolinc-domain-security
source_filename: mastercontrolinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mastercontrol.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 01:50:19 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: mastercontrol.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mastercontrolinc/security/mastercontrolinc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Quality Management
- Manufacturing Execution
- Asset Management
- Life Sciences
- Regulated Industries
- AI Platform
---
