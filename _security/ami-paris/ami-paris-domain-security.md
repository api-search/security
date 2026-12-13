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
  domain: amiparis.com
  spf: true
hosts:
- cert_expires: Mar  2 05:09:10 2027 GMT
  host: amiparis.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  6 20:19:35 2027 GMT
  host: www.amiparis.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AMI Paris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AMI Paris, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AMI Paris
provider_slug: ami-paris
slug: ami-paris-domain-security
source_filename: ami-paris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amiparis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:09:10 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: www.amiparis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 20:19:35 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: amiparis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ami-paris/security/ami-paris-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Fashion
- Retail
- E-Commerce
- Shopify
- Agentic Commerce
- Universal Commerce Protocol
---
