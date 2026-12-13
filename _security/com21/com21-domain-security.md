---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: com21.com
  spf: false
hosts:
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: www.com21.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MoneyHome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MoneyHome, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MoneyHome
provider_slug: com21
slug: com21-domain-security
source_filename: com21-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.com21.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: com21.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/com21/security/com21-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Education
- Investing
- Personal Finance
- Money Management
---
