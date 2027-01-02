---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: infinilearn.com
  spf: true
hosts:
- cert_expires: Feb  2 09:18:09 2027 GMT
  host: infinilearn.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infinilearn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinilearn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Infinilearn
provider_slug: infinilearn
slug: infinilearn-domain-security
source_filename: infinilearn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infinilearn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:18:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: infinilearn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinilearn/security/infinilearn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Math
- Classroom Tools
- Parent Dashboard
- Teacher Dashboard
- Homeschool
---
