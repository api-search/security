---
api_specs:
- filename: powershop-data-holder-customers-api-openapi.yml
  format: yaml
  label: Powershop Data Holder Customers API
  slug: powershop-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-data-holder-customers-api-openapi.yml
- filename: powershop-data-holder-operations-api-openapi.yml
  format: yaml
  label: Powershop Data Holder Operations API
  slug: powershop-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-data-holder-operations-api-openapi.yml
- filename: powershop-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: Powershop Distributed Energy Resources API
  slug: powershop-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-distributed-energy-resources-api-openapi.yml
- filename: powershop-electricity-service-points-api-openapi.yml
  format: yaml
  label: Powershop Electricity Service Points API
  slug: powershop-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-electricity-service-points-api-openapi.yml
- filename: powershop-electricity-usage-api-openapi.yml
  format: yaml
  label: Powershop Electricity Usage API
  slug: powershop-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-electricity-usage-api-openapi.yml
- filename: powershop-energy-account-balances-api-openapi.yml
  format: yaml
  label: Powershop Energy Account Balances API
  slug: powershop-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-energy-account-balances-api-openapi.yml
- filename: powershop-energy-account-billing-api-openapi.yml
  format: yaml
  label: Powershop Energy Account Billing API
  slug: powershop-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-energy-account-billing-api-openapi.yml
- filename: powershop-energy-accounts-api-openapi.yml
  format: yaml
  label: Powershop Energy Accounts API
  slug: powershop-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-energy-accounts-api-openapi.yml
- filename: powershop-energy-plans-api-openapi.yml
  format: yaml
  label: Powershop Energy Plans API
  slug: powershop-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powershop/openapi/powershop-energy-plans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: powershop.com.au
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - facebook
  - microsoft
  - miro
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: energymadeeasy.gov.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.powershop.com.au
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: cdr.energymadeeasy.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Powershop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Powershop, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Powershop
provider_slug: powershop
slug: powershop-domain-security
source_filename: powershop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.powershop.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\n- host: cdr.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: powershop.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: energymadeeasy.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/powershop/security/powershop-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Gas
- Consumer Data Right
- Energy Retail
- Smart Metering
- Solar
- Tariffs
- Open Data
---
