---
api_specs:
- filename: boundra-io-evaluate-api-openapi.yml
  format: yaml
  label: Boundra Evaluate API
  slug: boundra-io-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-evaluate-api-openapi.yml
- filename: boundra-io-evaluations-api-openapi.yml
  format: yaml
  label: Boundra Evaluations API
  slug: boundra-io-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-evaluations-api-openapi.yml
- filename: boundra-io-revenue-api-openapi.yml
  format: yaml
  label: Boundra Revenue API
  slug: boundra-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-revenue-api-openapi.yml
- filename: boundra-io-verdict-key-api-openapi.yml
  format: yaml
  label: Boundra Verdict Key API
  slug: boundra-io-verdict-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-verdict-key-api-openapi.yml
- filename: boundra-io-well-known-api-openapi.yml
  format: yaml
  label: Boundra .well Known API
  slug: boundra-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boundra.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 18 05:13:10 2027 GMT
  host: boundra.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boundra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boundra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Boundra
provider_slug: boundra-io
slug: boundra-io-domain-security
source_filename: boundra-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boundra.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 05:13:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: boundra.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boundra-io/security/boundra-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Payments
- AI Agents
- Agentic Payments
- x402
- MCP
- Policy
- Authorization
- Open Source
---
