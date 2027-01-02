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
  domain: navigatormedicines.com
  spf: true
hosts:
- cert_expires: Jan 27 15:30:51 2027 GMT
  host: www.navigatormedicines.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Navigator Medicines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Navigator Medicines, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Navigator Medicines
provider_slug: navigator-medicines
slug: navigator-medicines-domain-security
source_filename: navigator-medicines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.navigatormedicines.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:30:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: navigatormedicines.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navigator-medicines/security/navigator-medicines-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- Biopharma
- Clinical Stage
- Inflammatory Diseases
- Autoimmune
---
