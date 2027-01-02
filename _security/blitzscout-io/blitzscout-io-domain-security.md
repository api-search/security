---
api_specs:
- filename: blitzscout-io-callability-api-openapi.yml
  format: yaml
  label: Blitzscout Callability API
  slug: blitzscout-io-callability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-callability-api-openapi.yml
- filename: blitzscout-io-changes-api-openapi.yml
  format: yaml
  label: Blitzscout Changes API
  slug: blitzscout-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-changes-api-openapi.yml
- filename: blitzscout-io-demand-api-openapi.yml
  format: yaml
  label: Blitzscout Demand API
  slug: blitzscout-io-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-demand-api-openapi.yml
- filename: blitzscout-io-live-api-openapi.yml
  format: yaml
  label: Blitzscout Live API
  slug: blitzscout-io-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-live-api-openapi.yml
- filename: blitzscout-io-offers-api-openapi.yml
  format: yaml
  label: Blitzscout Offers API
  slug: blitzscout-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-offers-api-openapi.yml
- filename: blitzscout-io-platforms-api-openapi.yml
  format: yaml
  label: Blitzscout Platforms API
  slug: blitzscout-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-platforms-api-openapi.yml
- filename: blitzscout-io-servers-api-openapi.yml
  format: yaml
  label: Blitzscout Servers API
  slug: blitzscout-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-servers-api-openapi.yml
- filename: blitzscout-io-status-api-openapi.yml
  format: yaml
  label: Blitzscout Status API
  slug: blitzscout-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitzscout-io/openapi/blitzscout-io-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blitzscout.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 22:47:20 2027 GMT
  host: blitzscout.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blitzscout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blitzscout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blitzscout
provider_slug: blitzscout-io
slug: blitzscout-io-domain-security
source_filename: blitzscout-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blitzscout.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:47:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blitzscout.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blitzscout-io/security/blitzscout-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MCP
- E-Commerce
- Agentic Commerce
- Directory
- Monitoring
- Availability
- AI Agents
---
