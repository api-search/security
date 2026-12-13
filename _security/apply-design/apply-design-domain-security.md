---
api_specs:
- filename: apply-design-openapi-generated.yml
  format: yaml
  label: Apply Design API
  slug: apply-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apply-design/openapi/_ae-authored/apply-design-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: applydesign.io
  spf: true
hosts:
- cert_expires: Jan 28 23:16:27 2027 GMT
  host: www.applydesign.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apply Design Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apply Design, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Apply Design
provider_slug: apply-design
slug: apply-design-domain-security
source_filename: apply-design-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.applydesign.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:16:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: applydesign.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apply-design/security/apply-design-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Virtual Staging
- Real Estate
- Artificial Intelligence
- Interior Design
- Furniture Removal
- Image Processing
- PropTech
---
