---
api_specs:
- filename: energyaustralia-data-holder-customers-api-openapi.yml
  format: yaml
  label: EnergyAustralia Data Holder Customers API
  slug: energyaustralia-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-data-holder-customers-api-openapi.yml
- filename: energyaustralia-data-holder-operations-api-openapi.yml
  format: yaml
  label: EnergyAustralia Data Holder Operations API
  slug: energyaustralia-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-data-holder-operations-api-openapi.yml
- filename: energyaustralia-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: EnergyAustralia Distributed Energy Resources API
  slug: energyaustralia-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-distributed-energy-resources-api-openapi.yml
- filename: energyaustralia-electricity-service-points-api-openapi.yml
  format: yaml
  label: EnergyAustralia Electricity Service Points API
  slug: energyaustralia-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-electricity-service-points-api-openapi.yml
- filename: energyaustralia-electricity-usage-api-openapi.yml
  format: yaml
  label: EnergyAustralia Electricity Usage API
  slug: energyaustralia-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-electricity-usage-api-openapi.yml
- filename: energyaustralia-energy-account-balances-api-openapi.yml
  format: yaml
  label: EnergyAustralia Energy Account Balances API
  slug: energyaustralia-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-energy-account-balances-api-openapi.yml
- filename: energyaustralia-energy-account-billing-api-openapi.yml
  format: yaml
  label: EnergyAustralia Energy Account Billing API
  slug: energyaustralia-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-energy-account-billing-api-openapi.yml
- filename: energyaustralia-energy-accounts-api-openapi.yml
  format: yaml
  label: EnergyAustralia Energy Accounts API
  slug: energyaustralia-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-energy-accounts-api-openapi.yml
- filename: energyaustralia-energy-plans-api-openapi.yml
  format: yaml
  label: EnergyAustralia Energy Plans API
  slug: energyaustralia-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energyaustralia/openapi/energyaustralia-energy-plans-api-openapi.yml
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
  domain: energyaustralia.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - microsoft
  - miro
  - openai
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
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
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: www.energyaustralia.com.au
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
name: EnergyAustralia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EnergyAustralia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EnergyAustralia
provider_slug: energyaustralia
slug: energyaustralia-domain-security
source_filename: energyaustralia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.energyaustralia.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: null\n- host: www.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 06:18:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cdr.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: energyaustralia.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: energymadeeasy.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/energyaustralia/security/energyaustralia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Gas
- Energy Retailer
- Consumer Data Right
- CDR
- Product Reference Data
- Smart Metering
- Energy Markets
- Renewables
---
