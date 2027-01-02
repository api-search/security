---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: entek.com
  spf: true
hosts:
- cert_expires: Jan 25 16:24:34 2027 GMT
  host: entek.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Entek International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Entek International, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Entek International
provider_slug: entek
slug: entek-domain-security
source_filename: entek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: entek.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:24:34 2027 GMT\n  hsts: false\ndomains:\n- domain: entek.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entek/security/entek-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Battery
- Manufacturing
- Energy Storage
- Extrusion
---
