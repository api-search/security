---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: liberatemedical.com
  spf: true
hosts:
- cert_expires: Jan 18 20:38:50 2027 GMT
  host: liberatemedical.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Liberate Medical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Liberate Medical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Liberate Medical
provider_slug: liberatemedical
slug: liberatemedical-domain-security
source_filename: liberatemedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: liberatemedical.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:38:50 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: liberatemedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liberatemedical/security/liberatemedical-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Medical Devices
- Respiratory Care
- Healthcare
- Ventilation
---
