---
api_specs:
- filename: regions-financial-account-information-api-openapi.yml
  format: yaml
  label: regions-financial Account Information API
  slug: regions-financial-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regions-financial/openapi/regions-financial-account-information-api-openapi.yml
- filename: regions-financial-consent-api-openapi.yml
  format: yaml
  label: regions-financial Consent API
  slug: regions-financial-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regions-financial/openapi/regions-financial-consent-api-openapi.yml
- filename: regions-financial-customer-api-openapi.yml
  format: yaml
  label: regions-financial Customer API
  slug: regions-financial-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regions-financial/openapi/regions-financial-customer-api-openapi.yml
- filename: regions-financial-payments-api-openapi.yml
  format: yaml
  label: regions-financial Payments API
  slug: regions-financial-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regions-financial/openapi/regions-financial-payments-api-openapi.yml
- filename: regions-financial-transactions-api-openapi.yml
  format: yaml
  label: regions-financial Transactions API
  slug: regions-financial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regions-financial/openapi/regions-financial-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 iodef "mailto:was@regions.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: regions.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: www.regions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: ir.regions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.regions.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Regions Financial Corporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regions Financial Corporation, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Regions Financial Corporation
provider_slug: regions-financial
slug: regions-financial-domain-security
source_filename: regions-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.regions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: ir.regions.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.regions.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: regions.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:was@regions.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regions-financial/security/regions-financial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- Financial Services
- Open Banking
- FDX
- Consumer Banking
- Wealth Management
- Fortune 500
---
