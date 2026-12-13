---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bluedoor.sh
  spf: true
hosts:
- cert_expires: Mar  6 17:40:41 2027 GMT
  host: bluedoor.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bluedoor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bluedoor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bluedoor
provider_slug: bluedoor
slug: bluedoor-domain-security
source_filename: bluedoor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bluedoor.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:40:41 2027 GMT\n  hsts: false\ndomains:\n- domain: bluedoor.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bluedoor/security/bluedoor-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- IoT
- Access Control
- Startups
---
