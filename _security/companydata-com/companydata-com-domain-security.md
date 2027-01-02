---
api_specs:
- filename: companydata-com-company-api-openapi.yml
  format: yaml
  label: CompanyData Company API
  slug: companydata-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-com/openapi/companydata-com-company-api-openapi.yml
- filename: companydata-com-corporate-structure-api-openapi.yml
  format: yaml
  label: CompanyData Corporate Structure API
  slug: companydata-com-corporate-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-com/openapi/companydata-com-corporate-structure-api-openapi.yml
- filename: companydata-com-domain-enrichment-api-openapi.yml
  format: yaml
  label: CompanyData Domain Enrichment API
  slug: companydata-com-domain-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-com/openapi/companydata-com-domain-enrichment-api-openapi.yml
- filename: companydata-com-lookup-api-openapi.yml
  format: yaml
  label: CompanyData Lookup API
  slug: companydata-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-com/openapi/companydata-com-lookup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: companydata.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 14:57:14 2027 GMT
  host: companydata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 15:47:38 2027 GMT
  host: app.companydata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CompanyData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CompanyData, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CompanyData
provider_slug: companydata-com
slug: companydata-com-domain-security
source_filename: companydata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: companydata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:57:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.companydata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:47:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: companydata.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/companydata-com/security/companydata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Company Data
- Business Registry
- B2B Data
- Data Enrichment
- KYC
- KYB
- Lead Generation
- MCP
---
