---
api_specs:
- filename: alinta-energy-data-holder-customers-api-openapi.yml
  format: yaml
  label: Alinta Energy Data Holder Customers API
  slug: alinta-energy-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-data-holder-customers-api-openapi.yml
- filename: alinta-energy-data-holder-operations-api-openapi.yml
  format: yaml
  label: Alinta Energy Data Holder Operations API
  slug: alinta-energy-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-data-holder-operations-api-openapi.yml
- filename: alinta-energy-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: Alinta Energy Distributed Energy Resources API
  slug: alinta-energy-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-distributed-energy-resources-api-openapi.yml
- filename: alinta-energy-electricity-service-points-api-openapi.yml
  format: yaml
  label: Alinta Energy Electricity Service Points API
  slug: alinta-energy-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-electricity-service-points-api-openapi.yml
- filename: alinta-energy-electricity-usage-api-openapi.yml
  format: yaml
  label: Alinta Energy Electricity Usage API
  slug: alinta-energy-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-electricity-usage-api-openapi.yml
- filename: alinta-energy-energy-account-balances-api-openapi.yml
  format: yaml
  label: Alinta Energy Account Balances API
  slug: alinta-energy-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-energy-account-balances-api-openapi.yml
- filename: alinta-energy-energy-account-billing-api-openapi.yml
  format: yaml
  label: Alinta Energy Account Billing API
  slug: alinta-energy-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-energy-account-billing-api-openapi.yml
- filename: alinta-energy-energy-accounts-api-openapi.yml
  format: yaml
  label: Alinta Energy Accounts API
  slug: alinta-energy-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-energy-accounts-api-openapi.yml
- filename: alinta-energy-energy-plans-api-openapi.yml
  format: yaml
  label: Alinta Energy Plans API
  slug: alinta-energy-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alinta-energy/openapi/alinta-energy-energy-plans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "www.digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alintaenergy.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  7 03:52:10 2027 GMT
  host: www.alintaenergy.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: public.cdr.alintaenergy.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Alinta Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alinta Energy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alinta Energy
provider_slug: alinta-energy
slug: alinta-energy-domain-security
source_filename: alinta-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alintaenergy.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:52:10 2027 GMT\n  hsts: null\n- host: public.cdr.alintaenergy.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: alintaenergy.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"www.digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alinta-energy/security/alinta-energy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Gas
- Energy Retail
- Consumer Data Right
- CDR
- Open Energy Data
- Smart Metering
- Renewables
- Generation
---
