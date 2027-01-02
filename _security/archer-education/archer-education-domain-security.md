---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: archeredu.com
  spf: true
hosts:
- cert_expires: Jan 31 09:42:59 2027 GMT
  host: www.archeredu.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Archer Education Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Archer Education, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Archer Education
provider_slug: archer-education
slug: archer-education-domain-security
source_filename: archer-education-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.archeredu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:42:59 2027 GMT\n  hsts: false\ndomains:\n- domain: archeredu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/archer-education/security/archer-education-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Higher Education
- EdTech
- Enrollment Marketing
- Digital Marketing
- E-Learning
- Student Retention
---
