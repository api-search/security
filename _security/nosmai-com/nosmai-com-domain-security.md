---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: nosmai.com
  spf: true
hosts:
- cert_expires: Jan 31 14:59:47 2027 GMT
  host: nosmai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nosmai Effects Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nosmai Effects, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nosmai Effects
provider_slug: nosmai-com
slug: nosmai-com-domain-security
source_filename: nosmai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nosmai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:59:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nosmai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nosmai-com/security/nosmai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Augmented Reality
- SDK
- Real-Time
- Camera
- Effects
---
