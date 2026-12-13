---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: useproductify.com
  spf: false
hosts:
- cert_expires: Jan 19 19:37:56 2027 GMT
  host: useproductify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Productify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Productify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Productify
provider_slug: useproductify-com
slug: useproductify-com-domain-security
source_filename: useproductify-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useproductify.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:37:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useproductify.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useproductify-com/security/useproductify-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Automation
- Printify
- Artificial Intelligence
- Bulk Upload
---
