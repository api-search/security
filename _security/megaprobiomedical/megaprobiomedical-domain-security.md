---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: megaprobio.com
  spf: true
hosts:
- cert_expires: Mar  3 14:38:36 2027 GMT
  host: www.megaprobio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Megaprobiomedical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Megaprobiomedical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Megaprobiomedical
provider_slug: megaprobiomedical
slug: megaprobiomedical-domain-security
source_filename: megaprobiomedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.megaprobio.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  3 14:38:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: megaprobio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/megaprobiomedical/security/megaprobiomedical-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Biomedical
- Nanomedicine
- Taiwan
- Healthcare
---
