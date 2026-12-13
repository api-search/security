---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: linushealth.com
  spf: true
hosts:
- cert_expires: Jan 25 12:34:42 2027 GMT
  host: linushealth.com
  hsts: true
  hsts_max_age: 3628800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Linus Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linus Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Linus Health
provider_slug: linus-health
slug: linus-health-domain-security
source_filename: linus-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linushealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:34:42 2027 GMT\n  hsts: true\n  hsts_max_age: 3628800\ndomains:\n- domain: linushealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linus-health/security/linus-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Cognitive
- Brain
- Diagnostics
- Artificial Intelligence
---
