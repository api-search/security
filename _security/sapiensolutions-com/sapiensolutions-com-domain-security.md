---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: sapiensolutions.com
  spf: true
hosts:
- cert_expires: Jan 12 21:18:46 2027 GMT
  host: sapiensolutions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sapien Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sapien Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sapien Solutions
provider_slug: sapiensolutions-com
slug: sapiensolutions-com-domain-security
source_filename: sapiensolutions-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sapiensolutions.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 21:18:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sapiensolutions.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sapiensolutions-com/security/sapiensolutions-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Automation
- Software
- IT
- Cleveland
- Services
---
