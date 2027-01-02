---
api_specs:
- filename: apex-tat-va-store-health-api-openapi.yml
  format: yaml
  label: Apex Tatva Health API
  slug: apex-tat-va-store-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apex-tat-va-store/openapi/apex-tat-va-store-health-api-openapi.yml
- filename: apex-tat-va-store-public-api-openapi.yml
  format: yaml
  label: Apex Tatva Public API
  slug: apex-tat-va-store-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apex-tat-va-store/openapi/apex-tat-va-store-public-api-openapi.yml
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
  domain: apex-tat-va.store
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 21:14:28 2027 GMT
  host: apex-tat-va.store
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
name: Apex Tatva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apex Tatva, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Apex Tatva
provider_slug: apex-tat-va-store
slug: apex-tat-va-store-domain-security
source_filename: apex-tat-va-store-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apex-tat-va.store\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:14:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apex-tat-va.store\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apex-tat-va-store/security/apex-tat-va-store-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Botanicals
- Provenance
- Traditional Medicine
- Herbal
- MCP
- AI Agents
- Knowledge Base
---
