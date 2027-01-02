---
api_specs:
- filename: clearbank-accounts-api-openapi.yml
  format: yaml
  label: ClearBank Accounts API
  slug: clearbank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-accounts-api-openapi.yml
- filename: clearbank-createfxquoteendpoint-api-openapi.yml
  format: yaml
  label: ClearBank Create Fx Quote Endpoint API
  slug: clearbank-createfxquoteendpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-createfxquoteendpoint-api-openapi.yml
- filename: clearbank-customer-api-openapi.yml
  format: yaml
  label: ClearBank Customer API
  slug: clearbank-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-customer-api-openapi.yml
- filename: clearbank-customer-due-diligence-api-openapi.yml
  format: yaml
  label: ClearBank Customer Due Diligence API
  slug: clearbank-customer-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-customer-due-diligence-api-openapi.yml
- filename: clearbank-externalcrossbordercustomerpaymentsv4-api-openapi.yml
  format: yaml
  label: ClearBank External Cross Border Customer Payments V4 API
  slug: clearbank-externalcrossbordercustomerpaymentsv4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalcrossbordercustomerpaymentsv4-api-openapi.yml
- filename: clearbank-externalcustomerpaymentsv6-api-openapi.yml
  format: yaml
  label: ClearBank External Customer Payments V6 API
  slug: clearbank-externalcustomerpaymentsv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalcustomerpaymentsv6-api-openapi.yml
- filename: clearbank-externalinstitutionpaymentsv6-api-openapi.yml
  format: yaml
  label: ClearBank External Institution Payments V6 API
  slug: clearbank-externalinstitutionpaymentsv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalinstitutionpaymentsv6-api-openapi.yml
- filename: clearbank-externalreturnpaymentsv6-api-openapi.yml
  format: yaml
  label: ClearBank External Return Payments V6 API
  slug: clearbank-externalreturnpaymentsv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalreturnpaymentsv6-api-openapi.yml
- filename: clearbank-fpspayments-api-openapi.yml
  format: yaml
  label: ClearBank Fps Payments API
  slug: clearbank-fpspayments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-fpspayments-api-openapi.yml
- filename: clearbank-fx-orders-api-openapi.yml
  format: yaml
  label: ClearBank Fx Orders API
  slug: clearbank-fx-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-fx-orders-api-openapi.yml
- filename: clearbank-payments-api-openapi.yml
  format: yaml
  label: ClearBank Payments API
  slug: clearbank-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-payments-api-openapi.yml
- filename: clearbank-retail-api-openapi.yml
  format: yaml
  label: ClearBank Retail API
  slug: clearbank-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-retail-api-openapi.yml
- filename: clearbank-sct-payments-api-openapi.yml
  format: yaml
  label: ClearBank SCT Payments API
  slug: clearbank-sct-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-sct-payments-api-openapi.yml
- filename: clearbank-secondaryreferencedata-api-openapi.yml
  format: yaml
  label: ClearBank Secondary Reference Data API
  slug: clearbank-secondaryreferencedata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-secondaryreferencedata-api-openapi.yml
- filename: clearbank-co-p-api-openapi.yml
  format: yaml
  label: ClearBank Co P API
  slug: clearbank-co-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-co-p-api-openapi.yml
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
  domain: clear.bank
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clearbank.co.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 02:28:49 2027 GMT
  host: www.clear.bank
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:06:19 2027 GMT
  host: institution-api.clearbank.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ClearBank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClearBank, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ClearBank
provider_slug: clearbank
slug: clearbank-domain-security
source_filename: clearbank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clear.bank\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:28:49 2027 GMT\n  hsts: null\n- host: institution-api.clearbank.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:06:19 2027 GMT\n  hsts: null\ndomains:\n- domain: clear.bank\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: clearbank.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearbank/security/clearbank-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Banking as a Service
- Embedded Banking
- Payments
- Clearing
- Faster Payments
- CHAPS
- Multi-Currency
- Foreign Exchange
- Open Banking
- United Kingdom
- Fintech
---
