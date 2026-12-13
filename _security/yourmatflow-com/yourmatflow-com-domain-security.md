---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: yourmatflow.com
  spf: false
hosts:
- cert_expires: Feb 21 06:58:15 2027 GMT
  host: yourmatflow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MatFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MatFlow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MatFlow
provider_slug: yourmatflow-com
slug: yourmatflow-com-domain-security
source_filename: yourmatflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yourmatflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:58:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: yourmatflow.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yourmatflow-com/security/yourmatflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Martial Arts Gyms
- Gym Automation
- Front Desk
- Payment Recovery
- CRM
- Member Communication
---
