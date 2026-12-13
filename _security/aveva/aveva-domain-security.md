---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: aveva.com
  spf: true
hosts:
- cert_expires: Feb  6 07:11:58 2027 GMT
  host: www.aveva.com
  hsts: true
  hsts_max_age: 15638400
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 25 15:26:07 2027 GMT
  host: docs.aveva.com
  hsts: true
  hsts_max_age: 15638400
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.connect.aveva.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AVEVA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AVEVA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AVEVA
provider_slug: aveva
slug: aveva-domain-security
source_filename: aveva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aveva.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:11:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15638400\n- host: docs.aveva.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:26:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15638400\n- host: api.connect.aveva.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aveva.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aveva/security/aveva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SCADA
- MES
- Industrial Automation
- Manufacturing
- Industrial IoT
- Industrial Data
- Energy
- Industrial
---
