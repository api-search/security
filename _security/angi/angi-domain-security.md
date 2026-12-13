---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: angi.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: intercom.help
  spf: false
hosts:
- cert_expires: Feb  1 20:12:33 2027 GMT
  host: www.angi.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: intercom.help
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:18:39 2027 GMT
  host: help.servicetitan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Angi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Angi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Angi
provider_slug: angi
slug: angi-domain-security
source_filename: angi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.angi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:12:33 2027 GMT\n  hsts: null\n- host: intercom.help\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.servicetitan.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:18:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: angi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: intercom.help\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angi/security/angi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Home Services
- Marketplace
- Leads
- Angie's List
- Home Advisor
- IaC
- Webhook
- Reviews
- Ratings
- Local Services
- Consumer
- Contractors
---
