---
api_specs:
- filename: dealsapi-dev-deals-api-openapi.yml
  format: yaml
  label: Deals API Deals API
  slug: dealsapi-dev-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealsapi-dev/openapi/dealsapi-dev-deals-api-openapi.yml
- filename: dealsapi-dev-object-api-openapi.yml
  format: yaml
  label: Deals API Object API
  slug: dealsapi-dev-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealsapi-dev/openapi/dealsapi-dev-object-api-openapi.yml
- filename: dealsapi-dev-tools-api-openapi.yml
  format: yaml
  label: Deals API Tools API
  slug: dealsapi-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealsapi-dev/openapi/dealsapi-dev-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dealsapi.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 00:50:38 2027 GMT
  host: dealsapi.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deals API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deals API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Deals API
provider_slug: dealsapi-dev
slug: dealsapi-dev-domain-security
source_filename: dealsapi-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dealsapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:50:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dealsapi.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dealsapi-dev/security/dealsapi-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Food
- Restaurant
- Deals
- Local Search
- Geolocation
- MCP
- AI Agents
- Open Source
---
