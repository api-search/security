---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vendor.watch
  spf: true
hosts:
- cert_expires: Jan 23 01:55:03 2027 GMT
  host: vendor.watch
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VendorWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VendorWatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VendorWatch
provider_slug: vendor-watch
slug: vendor-watch-domain-security
source_filename: vendor-watch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vendor.watch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:55:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vendor.watch\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vendor-watch/security/vendor-watch-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Software-as-a-Service
- Compliance
- Privacy
- Vendor Management
- Transparency
---
