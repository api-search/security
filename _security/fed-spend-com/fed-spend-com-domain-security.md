---
api_specs:
- filename: fed-spend-com-contracts-api-openapi.yml
  format: yaml
  label: Fed-Spend Contracts API
  slug: fed-spend-com-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fed-spend-com/openapi/fed-spend-com-contracts-api-openapi.yml
- filename: fed-spend-com-search-api-openapi.yml
  format: yaml
  label: Fed-Spend Search API
  slug: fed-spend-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fed-spend-com/openapi/fed-spend-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fed-spend.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 11:11:48 2027 GMT
  host: fed-spend.com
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
name: Fed-Spend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fed-Spend, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fed-Spend
provider_slug: fed-spend-com
slug: fed-spend-com-domain-security
source_filename: fed-spend-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fed-spend.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:11:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fed-spend.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fed-spend-com/security/fed-spend-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Business Intelligence
- Government
- Federal Spending
- Data Analytics
- Contract Intelligence
- Company
---
