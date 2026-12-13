---
api_specs:
- filename: lendflow-openapi-generated.yml
  format: yaml
  label: Lendflow API
  slug: lendflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendflow/openapi/_ae-authored/lendflow-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lendflow.com
  spf: true
hosts:
- cert_expires: Jan  7 16:10:41 2027 GMT
  host: www.lendflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lendflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lendflow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lendflow
provider_slug: lendflow
slug: lendflow-domain-security
source_filename: lendflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lendflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 16:10:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lendflow.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lendflow/security/lendflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Embedded Credit
- Lending Platform
- Software-as-a-Service
- Financial Services
---
