---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lifeforce.com
  spf: false
hosts:
- cert_expires: Feb 19 02:40:51 2027 GMT
  host: www.lifeforce.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Life Force Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Life Force, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Life Force
provider_slug: lifeforce
slug: lifeforce-domain-security
source_filename: lifeforce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lifeforce.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:40:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lifeforce.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifeforce/security/lifeforce-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Health
- Precision Medicine
- Biomarkers
- Wellness
- Platform
---
