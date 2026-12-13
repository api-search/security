---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: intocare.com
  spf: true
hosts:
- cert_expires: Dec 18 23:59:59 2026 GMT
  host: intocare.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Intocare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intocare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Intocare
provider_slug: intocare
slug: intocare-domain-security
source_filename: intocare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intocare.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 18 23:59:59 2026 GMT\n  hsts: false\ndomains:\n- domain: intocare.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intocare/security/intocare-domain-security.yml
summary_line: TLSv1.2
tags:
- Medical Devices
- Surgical Innovation
- China
- Healthcare
- Intelligent Devices
---
