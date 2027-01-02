---
api_specs:
- filename: subex-analytics-api-openapi.yml
  format: yaml
  label: Subex Analytics API
  slug: subex-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subex/openapi/subex-analytics-api-openapi.yml
- filename: subex-fraud-management-api-openapi.yml
  format: yaml
  label: Subex Fraud Management API
  slug: subex-fraud-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subex/openapi/subex-fraud-management-api-openapi.yml
- filename: subex-reconciliation-api-openapi.yml
  format: yaml
  label: Subex Reconciliation API
  slug: subex-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subex/openapi/subex-reconciliation-api-openapi.yml
- filename: subex-revenue-assurance-api-openapi.yml
  format: yaml
  label: Subex Revenue Assurance API
  slug: subex-revenue-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subex/openapi/subex-revenue-assurance-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: subex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
hosts:
- cert_expires: Mar  1 15:30:57 2027 GMT
  host: www.subex.com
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
name: Subex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Subex
provider_slug: subex
slug: subex-domain-security
source_filename: subex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.subex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:30:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: subex.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subex/security/subex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Telecommunications
- Revenue Assurance
- Fraud Prevention
- Analytics
- BSS/OSS
---
