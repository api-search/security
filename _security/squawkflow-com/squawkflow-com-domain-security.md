---
api_specs:
- filename: squawkflow-com-public-api-v1-api-openapi.yml
  format: yaml
  label: SquawkFlow Public API v1 API
  slug: squawkflow-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squawkflow-com/openapi/squawkflow-com-public-api-v1-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: squawkflow.com
  spf: true
hosts:
- cert_expires: Jan 15 03:59:03 2027 GMT
  host: squawkflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SquawkFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SquawkFlow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SquawkFlow
provider_slug: squawkflow-com
slug: squawkflow-com-domain-security
source_filename: squawkflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: squawkflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 03:59:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: squawkflow.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/squawkflow-com/security/squawkflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Trading
- Options
- Artificial Intelligence
- Market Data
---
