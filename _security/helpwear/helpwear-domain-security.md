---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: helpwear.ca
  spf: false
hosts:
- cert_expires: Feb 14 07:47:15 2027 GMT
  host: helpwear.ca
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HelpWear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HelpWear, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: HelpWear
provider_slug: helpwear
slug: helpwear-domain-security
source_filename: helpwear-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helpwear.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:47:15 2027 GMT\n  hsts: false\ndomains:\n- domain: helpwear.ca\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helpwear/security/helpwear-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Medical Devices
- Healthcare
- Cardiology
- ECG Monitoring
- Wearables
- Telemedicine
---
