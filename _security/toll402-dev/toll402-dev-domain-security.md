---
api_specs:
- filename: toll402-dev-api-openapi.json
  format: json
  label: Toll402 Api API
  slug: toll402-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toll402-dev/openapi/_original/toll402-dev-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toll402.dev
  spf: true
hosts:
- cert_expires: Feb  4 23:27:19 2027 GMT
  host: toll402.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Toll402 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toll402, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Toll402
provider_slug: toll402-dev
slug: toll402-dev-domain-security
source_filename: toll402-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toll402.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:27:19 2027 GMT\n  hsts: false\ndomains:\n- domain: toll402.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toll402-dev/security/toll402-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Payments
- Tools
- Directory
- Marketplace
---
