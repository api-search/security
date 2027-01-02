---
api_specs:
- filename: khoaphan-dev-a2a-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering A2a API
  slug: khoaphan-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-a2a-api-openapi.yml
- filename: khoaphan-dev-erc8004-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Erc8004 API
  slug: khoaphan-dev-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-erc8004-api-openapi.yml
- filename: khoaphan-dev-federation-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Federation API
  slug: khoaphan-dev-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-federation-api-openapi.yml
- filename: khoaphan-dev-intel-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Intel API
  slug: khoaphan-dev-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-intel-api-openapi.yml
- filename: khoaphan-dev-signals-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Signals API
  slug: khoaphan-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-signals-api-openapi.yml
- filename: khoaphan-dev-x402-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering X402 API
  slug: khoaphan-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: khoaphan.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 03:27:48 2027 GMT
  host: khoaphan.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Khoa Phan Engineering Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Khoa Phan Engineering, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Khoa Phan Engineering
provider_slug: khoaphan-dev
slug: khoaphan-dev-domain-security
source_filename: khoaphan-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: khoaphan.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:27:48 2027 GMT\n  hsts: false\ndomains:\n- domain: khoaphan.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/khoaphan-dev/security/khoaphan-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- A2A
- MCP
- AI Agents
- Agent Security
- Consulting
- Webhook
---
