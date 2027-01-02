---
api_specs:
- filename: ariba-invoices-api-openapi.yml
  format: yaml
  label: Ariba Invoices API
  slug: ariba-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-invoices-api-openapi.yml
- filename: ariba-purchase-order-line-items-api-openapi.yml
  format: yaml
  label: Ariba Purchase Order Line Items API
  slug: ariba-purchase-order-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-purchase-order-line-items-api-openapi.yml
- filename: ariba-purchase-orders-api-openapi.yml
  format: yaml
  label: Ariba Purchase Orders API
  slug: ariba-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-purchase-orders-api-openapi.yml
- filename: ariba-receipts-api-openapi.yml
  format: yaml
  label: Ariba Receipts API
  slug: ariba-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-receipts-api-openapi.yml
- filename: ariba-requisitions-api-openapi.yml
  format: yaml
  label: Ariba Requisitions API
  slug: ariba-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-requisitions-api-openapi.yml
- filename: ariba-suppliers-api-openapi.yml
  format: yaml
  label: Ariba Suppliers API
  slug: ariba-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-suppliers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ariba.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: May 21 23:59:59 2027 GMT
  host: www.ariba.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: help.sap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: api.sap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ariba Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ariba, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ariba
provider_slug: ariba
slug: ariba-domain-security
source_filename: ariba-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ariba.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: null\n- host: help.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ariba.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sap.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ariba/security/ariba-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Catalog Management
- Compliance
- Contracts
- Enterprise
- Integration
- Invoicing
- Procurement
- Risk Management
- SAP
- Sourcing
- Spend Analysis
- Supplier Lifecycle
- Suppliers
- Supply Chain
---
