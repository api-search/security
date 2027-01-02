---
api_specs:
- filename: energy-queensland-data-holder-customers-api-openapi.yml
  format: yaml
  label: Energy Queensland Data Holder Customers API
  slug: energy-queensland-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-data-holder-customers-api-openapi.yml
- filename: energy-queensland-data-holder-operations-api-openapi.yml
  format: yaml
  label: Energy Queensland Data Holder Operations API
  slug: energy-queensland-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-data-holder-operations-api-openapi.yml
- filename: energy-queensland-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: Energy Queensland Distributed Energy Resources API
  slug: energy-queensland-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-distributed-energy-resources-api-openapi.yml
- filename: energy-queensland-electricity-service-points-api-openapi.yml
  format: yaml
  label: Energy Queensland Electricity Service Points API
  slug: energy-queensland-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-electricity-service-points-api-openapi.yml
- filename: energy-queensland-electricity-usage-api-openapi.yml
  format: yaml
  label: Energy Queensland Electricity Usage API
  slug: energy-queensland-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-electricity-usage-api-openapi.yml
- filename: energy-queensland-energy-account-balances-api-openapi.yml
  format: yaml
  label: Energy Queensland Energy Account Balances API
  slug: energy-queensland-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-energy-account-balances-api-openapi.yml
- filename: energy-queensland-energy-account-billing-api-openapi.yml
  format: yaml
  label: Energy Queensland Energy Account Billing API
  slug: energy-queensland-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-energy-account-billing-api-openapi.yml
- filename: energy-queensland-energy-accounts-api-openapi.yml
  format: yaml
  label: Energy Queensland Energy Accounts API
  slug: energy-queensland-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-energy-accounts-api-openapi.yml
- filename: energy-queensland-energy-plans-api-openapi.yml
  format: yaml
  label: Energy Queensland Energy Plans API
  slug: energy-queensland-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-queensland/openapi/energy-queensland-energy-plans-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: energyq.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - miro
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
- cert_expires: Jan 20 02:48:04 2027 GMT
  host: www.energyq.com.au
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
name: Energy Queensland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Energy Queensland, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Energy Queensland
provider_slug: energy-queensland
slug: energy-queensland-domain-security
source_filename: energy-queensland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.energyq.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 02:48:04 2027 GMT\n  hsts: null\n- host: cdr.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: energyq.com.au\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: energymadeeasy.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n\
  \  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/energy-queensland/security/energy-queensland-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Grid
- Distribution Network
- Energy Retail
- Consumer Data Right
- CDR
- Product Reference Data
- Queensland
- Smart Metering
- Solar
- DER
- Open Data
---
