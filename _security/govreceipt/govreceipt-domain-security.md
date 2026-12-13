---
api_specs:
- filename: govreceipt-answers-api-openapi.yml
  format: yaml
  label: GovReceipt Answers API
  slug: govreceipt-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-answers-api-openapi.yml
- filename: govreceipt-catalog-api-openapi.yml
  format: yaml
  label: GovReceipt Catalog API
  slug: govreceipt-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-catalog-api-openapi.yml
- filename: govreceipt-interest-api-openapi.yml
  format: yaml
  label: GovReceipt Interest API
  slug: govreceipt-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-interest-api-openapi.yml
- filename: govreceipt-sample-api-openapi.yml
  format: yaml
  label: GovReceipt Sample API
  slug: govreceipt-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-sample-api-openapi.yml
- filename: govreceipt-status-api-openapi.yml
  format: yaml
  label: GovReceipt Status API
  slug: govreceipt-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-status-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: chatgpt.site
  spf: true
hosts:
- cert_expires: Feb 25 06:10:16 2027 GMT
  host: govreceipt.llarsen550.chatgpt.site
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GovReceipt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GovReceipt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GovReceipt
provider_slug: govreceipt
slug: govreceipt-domain-security
source_filename: govreceipt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: govreceipt.llarsen550.chatgpt.site\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:10:16 2027 GMT\n  hsts: null\ndomains:\n- domain: chatgpt.site\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govreceipt/security/govreceipt-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Governance
- DAO
- ENS
- Web3
- x402
- Agents
---
