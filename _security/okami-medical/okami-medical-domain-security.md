---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: okamimedical.com
  spf: true
hosts:
- cert_expires: Feb 17 00:16:44 2027 GMT
  host: okamimedical.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Okami Medical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Okami Medical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Okami Medical
provider_slug: okami-medical
slug: okami-medical-domain-security
source_filename: okami-medical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: okamimedical.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:16:44 2027 GMT\n  hsts: false\ndomains:\n- domain: okamimedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/okami-medical/security/okami-medical-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Medical Devices
- Vascular Occlusion
- Peripheral Vessels
- Healthcare
---
