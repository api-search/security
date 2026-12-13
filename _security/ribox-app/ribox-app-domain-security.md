---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: ribox.app
  spf: false
hosts:
- cert_expires: Jan 12 16:15:33 2027 GMT
  host: ribox.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EGORA Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EGORA Digital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: EGORA Digital
provider_slug: ribox-app
slug: ribox-app-domain-security
source_filename: ribox-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ribox.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 16:15:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ribox.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ribox-app/security/ribox-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Tools
- Privacy
- Web App
- Open Source
---
