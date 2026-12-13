---
api_specs:
- filename: stepshots-com-openapi-generated.yml
  format: yaml
  label: Stepshots API
  slug: stepshots-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stepshots-com/openapi/_ae-authored/stepshots-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: stepshots.com
  spf: true
hosts:
- cert_expires: Jan 16 16:09:16 2027 GMT
  host: stepshots.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stepshots Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stepshots, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stepshots
provider_slug: stepshots-com
slug: stepshots-com-domain-security
source_filename: stepshots-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stepshots.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 16:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stepshots.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stepshots-com/security/stepshots-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Interactive Demos
- Product Documentation
- CI Verification
- Guided Tours
- Viewer Analytics
---
