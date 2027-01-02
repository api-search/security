---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: clinikally.com
  spf: true
hosts:
- cert_expires: May 20 00:15:36 2027 GMT
  host: www.clinikally.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clinikally Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clinikally, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Clinikally
provider_slug: clinikally
slug: clinikally-domain-security
source_filename: clinikally-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clinikally.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 00:15:36 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: clinikally.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clinikally/security/clinikally-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Health
- Dermatology
- Telehealth
- E-Commerce
- Skincare
---
