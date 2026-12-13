---
api_specs:
- filename: riddle-com-openapi-generated.yml
  format: yaml
  label: Riddle API
  slug: riddle-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riddle-com/openapi/_ae-authored/riddle-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: riddle.com
  spf: true
hosts:
- cert_expires: Dec 11 23:59:59 2026 GMT
  host: riddle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Riddle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Riddle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Riddle
provider_slug: riddle-com
slug: riddle-com-domain-security
source_filename: riddle-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: riddle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 11 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: riddle.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/riddle-com/security/riddle-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quiz
- Engagement
- Marketing
- Interactive Content
- Software-as-a-Service
---
