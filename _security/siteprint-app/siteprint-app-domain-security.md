---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: siteprint.app
  spf: true
hosts:
- cert_expires: Jan  3 08:47:06 2027 GMT
  host: siteprint.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Siteprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siteprint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Siteprint
provider_slug: siteprint-app
slug: siteprint-app-domain-security
source_filename: siteprint-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siteprint.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 08:47:06 2027 GMT\n  hsts: false\ndomains:\n- domain: siteprint.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siteprint-app/security/siteprint-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Design
- Artificial Intelligence
- Software-as-a-Service
- Web Tool
---
