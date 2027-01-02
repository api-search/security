---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: nbmedical.com
  spf: true
hosts:
- cert_expires: Mar  3 10:25:34 2027 GMT
  host: www.nbmedical.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NB Medical Education Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NB Medical Education, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NB Medical Education
provider_slug: nbmedical
slug: nbmedical-domain-security
source_filename: nbmedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nbmedical.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:25:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nbmedical.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nbmedical/security/nbmedical-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CPD
- Medical Education
- Primary Care
- Online Courses
- Webinars
- AKT Question Bank
- Healthcare Professionals
---
