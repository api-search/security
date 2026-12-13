---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: impinj.com
  spf: true
hosts:
- cert_expires: Jan 19 14:47:26 2027 GMT
  host: www.impinj.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Impinj, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Impinj, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Impinj, Inc.
provider_slug: impinj
slug: impinj-domain-security
source_filename: impinj-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.impinj.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 14:47:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: impinj.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impinj/security/impinj-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- RFID
- Physical Intelligence
- Supply Chain
- Retail
- Manufacturing
- Logistics
- IoT
---
