---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: healthtech1.uk
  spf: true
hosts:
- cert_expires: Mar 15 14:43:32 2027 GMT
  host: www.healthtech1.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Healthtech-1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Healthtech-1, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Healthtech-1
provider_slug: healthtech-1
slug: healthtech-1-domain-security
source_filename: healthtech-1-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.healthtech1.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:43:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: healthtech1.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthtech-1/security/healthtech-1-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- NHS
- Automation
- Primary Care
- Patient Registration
- Health Tech
- United Kingdom
---
