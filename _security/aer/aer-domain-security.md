---
api_specs:
- filename: aer-data-holder-customers-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Data Holder Customers API
  slug: aer-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-data-holder-customers-api-openapi.yml
- filename: aer-data-holder-operations-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Data Holder Operations API
  slug: aer-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-data-holder-operations-api-openapi.yml
- filename: aer-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Distributed Energy Resources API
  slug: aer-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-distributed-energy-resources-api-openapi.yml
- filename: aer-electricity-service-points-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Electricity Service Points API
  slug: aer-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-electricity-service-points-api-openapi.yml
- filename: aer-electricity-usage-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Electricity Usage API
  slug: aer-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-electricity-usage-api-openapi.yml
- filename: aer-energy-account-balances-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Energy Account Balances API
  slug: aer-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-energy-account-balances-api-openapi.yml
- filename: aer-energy-account-billing-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Energy Account Billing API
  slug: aer-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-energy-account-billing-api-openapi.yml
- filename: aer-energy-accounts-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Energy Accounts API
  slug: aer-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-energy-accounts-api-openapi.yml
- filename: aer-energy-plans-api-openapi.yml
  format: yaml
  label: Australian Energy Regulator Energy Plans API
  slug: aer-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aer/openapi/aer-energy-plans-api-openapi.yml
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
  domain: aer.gov.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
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
- cert_expires: Feb 22 06:27:27 2027 GMT
  host: www.aer.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 06:18:51 2027 GMT
  host: www.energymadeeasy.gov.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: cdr.energymadeeasy.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Australian Energy Regulator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Energy Regulator, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Australian Energy Regulator
provider_slug: aer
slug: aer-domain-security
source_filename: aer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aer.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:27:27 2027 GMT\n  hsts: null\n- host: www.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 06:18:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cdr.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aer.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: energymadeeasy.gov.au\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aer/security/aer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Gas
- Energy Markets
- Consumer Data Right
- Retail Energy
- Regulations
- Government
- Open Data
- Smart Metering
---
