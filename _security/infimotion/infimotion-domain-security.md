---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: infimotion.com
  spf: true
hosts:
- cert_expires: Feb 20 07:41:06 2027 GMT
  host: www.infimotion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infimotion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infimotion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Infimotion
provider_slug: infimotion
slug: infimotion-domain-security
source_filename: infimotion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infimotion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:41:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: infimotion.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infimotion/security/infimotion-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Electric Drive
- Power Electronics
- Industrial Machinery
- Sustainability
---
