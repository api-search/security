---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: side.inc
  spf: true
hosts:
- cert_expires: Mar 30 09:17:26 2027 GMT
  host: side.inc
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Side Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Side, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Side
provider_slug: ptw
slug: ptw-domain-security
source_filename: ptw-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: side.inc\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 30 09:17:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: side.inc\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ptw/security/ptw-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Gaming
- Services
- QA
- Localization
- Audio
---
