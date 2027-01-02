---
api_specs:
- filename: fintelligence-ai-criminal-api-openapi.yml
  format: yaml
  label: Fintelligence Criminal API
  slug: fintelligence-ai-criminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-criminal-api-openapi.yml
- filename: fintelligence-ai-peps-api-openapi.yml
  format: yaml
  label: Fintelligence PEPs API
  slug: fintelligence-ai-peps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-peps-api-openapi.yml
- filename: fintelligence-ai-query-api-openapi.yml
  format: yaml
  label: Fintelligence Query API
  slug: fintelligence-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-query-api-openapi.yml
- filename: fintelligence-ai-sanctions-api-openapi.yml
  format: yaml
  label: Fintelligence Sanctions API
  slug: fintelligence-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-sanctions-api-openapi.yml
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
  domain: fintelligence.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 21 09:30:20 2027 GMT
  host: fintelligence.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fintelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fintelligence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fintelligence
provider_slug: fintelligence-ai
slug: fintelligence-ai-domain-security
source_filename: fintelligence-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 09:30:20 2027 GMT\n  hsts: false\ndomains:\n- domain: fintelligence.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fintelligence-ai/security/fintelligence-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AML
- KYC
- Sanctions Screening
- PEP Screening
- Adverse Media
- Compliance
- RegTech
- MCP
---
