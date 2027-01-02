---
api_specs:
- filename: simply-energy-data-holder-customers-api-openapi.yml
  format: yaml
  label: Simply Energy Data Holder Customers API
  slug: simply-energy-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-data-holder-customers-api-openapi.yml
- filename: simply-energy-data-holder-operations-api-openapi.yml
  format: yaml
  label: Simply Energy Data Holder Operations API
  slug: simply-energy-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-data-holder-operations-api-openapi.yml
- filename: simply-energy-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: Simply Energy Distributed Energy Resources API
  slug: simply-energy-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-distributed-energy-resources-api-openapi.yml
- filename: simply-energy-electricity-service-points-api-openapi.yml
  format: yaml
  label: Simply Energy Electricity Service Points API
  slug: simply-energy-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-electricity-service-points-api-openapi.yml
- filename: simply-energy-electricity-usage-api-openapi.yml
  format: yaml
  label: Simply Energy Electricity Usage API
  slug: simply-energy-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-electricity-usage-api-openapi.yml
- filename: simply-energy-energy-account-balances-api-openapi.yml
  format: yaml
  label: Simply Energy Account Balances API
  slug: simply-energy-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-energy-account-balances-api-openapi.yml
- filename: simply-energy-energy-account-billing-api-openapi.yml
  format: yaml
  label: Simply Energy Account Billing API
  slug: simply-energy-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-energy-account-billing-api-openapi.yml
- filename: simply-energy-energy-accounts-api-openapi.yml
  format: yaml
  label: Simply Energy Accounts API
  slug: simply-energy-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-energy-accounts-api-openapi.yml
- filename: simply-energy-energy-plans-api-openapi.yml
  format: yaml
  label: Simply Energy Plans API
  slug: simply-energy-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simply-energy/openapi/simply-energy-energy-plans-api-openapi.yml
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
  domain: simplyenergy.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: engie.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: www.simplyenergy.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 23:59:59 2027 GMT
  host: engie.com.au
  hsts: null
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
name: Simply Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simply Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Simply Energy
provider_slug: simply-energy
slug: simply-energy-domain-security
source_filename: simply-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.simplyenergy.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\n- host: engie.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:59:59 2027 GMT\n  hsts: null\n- host: cdr.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: simplyenergy.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: engie.com.au\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simply-energy/security/simply-energy-domain-security.yml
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
- Smart Metering
- Energy Markets
---
