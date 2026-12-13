---
api_specs:
- filename: ai-coustics-openapi-generated.yml
  format: yaml
  label: ai-coustics API
  slug: ai-coustics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-coustics/openapi/_ae-authored/ai-coustics-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: ai-coustics.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: ai-coustics.io
  spf: false
hosts:
- cert_expires: Jan 10 23:59:59 2027 GMT
  host: ai-coustics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 14:20:09 2027 GMT
  host: docs.ai-coustics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 24 05:25:11 2027 GMT
  host: api.ai-coustics.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ai-coustics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ai-coustics, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ai-coustics
provider_slug: ai-coustics
slug: ai-coustics-domain-security
source_filename: ai-coustics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai-coustics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ai-coustics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:20:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ai-coustics.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 05:25:11 2027 GMT\n  hsts: null\ndomains:\n- domain: ai-coustics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: ai-coustics.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-coustics/security/ai-coustics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Audio
- Speech Enhancement
- Voice AI
- Speech Recognition
- SDK
- Real-Time
- Machine Learning
---
