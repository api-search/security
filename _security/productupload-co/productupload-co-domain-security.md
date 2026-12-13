---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: productupload.co
  spf: true
hosts:
- cert_expires: Jan 18 10:47:37 2027 GMT
  host: productupload.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Product Upload Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Product Upload, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Product Upload
provider_slug: productupload-co
slug: productupload-co-domain-security
source_filename: productupload-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productupload.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:47:37 2027 GMT\n  hsts: false\ndomains:\n- domain: productupload.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productupload-co/security/productupload-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Automation
- Bulk Import
- Software-as-a-Service
- Dropshipping
---
