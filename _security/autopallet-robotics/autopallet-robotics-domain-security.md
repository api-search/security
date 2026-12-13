---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: autopallet.bot
  spf: true
hosts:
- cert_expires: Feb 28 03:29:14 2027 GMT
  host: autopallet.bot
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AutoPallet Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoPallet Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AutoPallet Robotics
provider_slug: autopallet-robotics
slug: autopallet-robotics-domain-security
source_filename: autopallet-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autopallet.bot\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:29:14 2027 GMT\n  hsts: false\ndomains:\n- domain: autopallet.bot\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autopallet-robotics/security/autopallet-robotics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Robotics
- Warehouse Automation
- Logistics
- Palletizing
- Hardware
---
