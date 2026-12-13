---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: repsworkout.com
  spf: true
hosts:
- cert_expires: Jan 25 10:17:58 2027 GMT
  host: repsworkout.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reps
provider_slug: repsworkout-com
slug: repsworkout-com-domain-security
source_filename: repsworkout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: repsworkout.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:17:58 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: repsworkout.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/repsworkout-com/security/repsworkout-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Health
- Mobile App
- Workout Tracker
- Artificial Intelligence
---
