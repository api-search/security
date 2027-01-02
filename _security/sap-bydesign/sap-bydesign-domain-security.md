---
api_specs:
- filename: sap-bydesign-analytics-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Analytics API
  slug: sap-bydesign-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-analytics-api-openapi.yml
- filename: sap-bydesign-crm-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign CRM API
  slug: sap-bydesign-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-crm-api-openapi.yml
- filename: sap-bydesign-financials-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Financials API
  slug: sap-bydesign-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-financials-api-openapi.yml
- filename: sap-bydesign-master-data-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Master Data API
  slug: sap-bydesign-master-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-master-data-api-openapi.yml
- filename: sap-bydesign-procurement-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Procurement API
  slug: sap-bydesign-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-procurement-api-openapi.yml
- filename: sap-bydesign-projects-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Projects API
  slug: sap-bydesign-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-projects-api-openapi.yml
- filename: sap-bydesign-sales-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Sales API
  slug: sap-bydesign-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-sales-api-openapi.yml
- filename: sap-bydesign-supply-chain-api-openapi.yml
  format: yaml
  label: SAP Business ByDesign Supply Chain API
  slug: sap-bydesign-supply-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-bydesign/openapi/sap-bydesign-supply-chain-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: www.sap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 02:19:21 2027 GMT
  host: community.sap.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: help.sap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SAP Business ByDesign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAP Business ByDesign, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SAP Business ByDesign
provider_slug: sap-bydesign
slug: sap-bydesign-domain-security
source_filename: sap-bydesign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: null\n- host: community.sap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:19:21 2027 GMT\n  hsts: false\n- host: help.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sap-bydesign/security/sap-bydesign-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ERP
- Cloud
- Mid-Market
- Finance
- CRM
- Procurement
- Supply Chain
- Project Management
- OData
- SOAP
- SAP
---
