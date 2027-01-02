---
api_specs:
- filename: fdx-account-information-api-openapi.yml
  format: yaml
  label: Financial Data Exchange (FDX) Account Information API
  slug: fdx-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdx/openapi/fdx-account-information-api-openapi.yml
- filename: fdx-account-statements-api-openapi.yml
  format: yaml
  label: Financial Data Exchange (FDX) Account Statements API
  slug: fdx-account-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdx/openapi/fdx-account-statements-api-openapi.yml
- filename: fdx-account-transactions-api-openapi.yml
  format: yaml
  label: Financial Data Exchange (FDX) Account Transactions API
  slug: fdx-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdx/openapi/fdx-account-transactions-api-openapi.yml
- filename: fdx-asset-transfer-networks-information-api-openapi.yml
  format: yaml
  label: Financial Data Exchange (FDX) Asset Transfer Networks Information API
  slug: fdx-asset-transfer-networks-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdx/openapi/fdx-asset-transfer-networks-information-api-openapi.yml
- filename: fdx-payment-networks-information-api-openapi.yml
  format: yaml
  label: Financial Data Exchange (FDX) Payment Networks Information API
  slug: fdx-payment-networks-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdx/openapi/fdx-payment-networks-information-api-openapi.yml
- filename: fdx-personal-information-api-openapi.yml
  format: yaml
  label: Financial Data Exchange (FDX) Personal Information API
  slug: fdx-personal-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdx/openapi/fdx-personal-information-api-openapi.yml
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
  domain: financialdataexchange.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: your-organization.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 22:36:03 2027 GMT
  host: financialdataexchange.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.financialdataexchange.org
  https: false
  https_record:
    present: false
- host: api.your-organization.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Financial Data Exchange (FDX) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Financial Data Exchange (FDX), probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Financial Data Exchange (FDX)
provider_slug: fdx
slug: fdx-domain-security
source_filename: fdx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: financialdataexchange.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:36:03 2027 GMT\n  hsts: false\n- host: api.financialdataexchange.org\n  https_record:\n    present: false\n  https: false\n- host: api.your-organization.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: financialdataexchange.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-organization.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fdx/security/fdx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial Data
- Open Banking
- Open Finance
- Financial Data Exchange
- Consumer-Permissioned
- Account Data
- Transaction
- Investment
- Insurance
- Tax Data
- Payroll
- REST
- OAuth
- FAPI
- CFPB 1033
- Authentication
---
