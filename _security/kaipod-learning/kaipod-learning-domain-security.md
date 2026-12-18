---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: kaipodlearning.com
  spf: true
hosts:
- cert_expires: Mar  6 16:57:53 2027 GMT
  host: www.kaipodlearning.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KaiPod Learning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KaiPod Learning, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: KaiPod Learning
provider_slug: kaipod-learning
slug: kaipod-learning-domain-security
source_filename: kaipod-learning-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kaipodlearning.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 16:57:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: kaipodlearning.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaipod-learning/security/kaipod-learning-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Education
- Microschools
- K-12
- School Management Software
- EdTech
- Tuition Billing
---
