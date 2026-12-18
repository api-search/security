---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: bridgeneurotech.com
  spf: true
hosts:
- cert_expires: Feb 24 12:50:47 2027 GMT
  host: www.bridgeneurotech.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bridge Neurotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bridge Neurotech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Bridge Neurotech
provider_slug: bridge-neurotech
slug: bridge-neurotech-domain-security
source_filename: bridge-neurotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bridgeneurotech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:50:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: bridgeneurotech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bridge-neurotech/security/bridge-neurotech-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Neurotechnology
- Brain-Computer Interface
- Ultrasound
- Medical Devices
- Healthcare
---
