---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: kardium.com
  spf: true
hosts:
- cert_expires: Jan 29 19:38:13 2027 GMT
  host: kardium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kardium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kardium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kardium
provider_slug: kardium
slug: kardium-domain-security
source_filename: kardium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kardium.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kardium.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kardium/security/kardium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Medical
- Cardiology
- Medical Devices
- Atrial Fibrillation
- Canada
---
