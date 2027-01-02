---
api_specs:
- filename: agl-energy-data-holder-customers-api-openapi.yml
  format: yaml
  label: AGL Energy Data Holder Customers API
  slug: agl-energy-data-holder-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-data-holder-customers-api-openapi.yml
- filename: agl-energy-data-holder-operations-api-openapi.yml
  format: yaml
  label: AGL Energy Data Holder Operations API
  slug: agl-energy-data-holder-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-data-holder-operations-api-openapi.yml
- filename: agl-energy-distributed-energy-resources-api-openapi.yml
  format: yaml
  label: AGL Energy Distributed Energy Resources API
  slug: agl-energy-distributed-energy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-distributed-energy-resources-api-openapi.yml
- filename: agl-energy-electricity-service-points-api-openapi.yml
  format: yaml
  label: AGL Energy Electricity Service Points API
  slug: agl-energy-electricity-service-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-electricity-service-points-api-openapi.yml
- filename: agl-energy-electricity-usage-api-openapi.yml
  format: yaml
  label: AGL Energy Electricity Usage API
  slug: agl-energy-electricity-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-electricity-usage-api-openapi.yml
- filename: agl-energy-energy-account-balances-api-openapi.yml
  format: yaml
  label: AGL Energy Account Balances API
  slug: agl-energy-energy-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-energy-account-balances-api-openapi.yml
- filename: agl-energy-energy-account-billing-api-openapi.yml
  format: yaml
  label: AGL Energy Account Billing API
  slug: agl-energy-energy-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-energy-account-billing-api-openapi.yml
- filename: agl-energy-energy-accounts-api-openapi.yml
  format: yaml
  label: AGL Energy Accounts API
  slug: agl-energy-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-energy-accounts-api-openapi.yml
- filename: agl-energy-energy-plans-api-openapi.yml
  format: yaml
  label: AGL Energy Plans API
  slug: agl-energy-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl-energy/openapi/agl-energy-energy-plans-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "pki.goog"
  - 0 issue "awstrust.com"
  - 0 issue "amazontrust.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agl.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - miro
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
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.agl.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: public.cdr.agl.com.au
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
name: AGL Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AGL Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AGL Energy
provider_slug: agl-energy
slug: agl-energy-domain-security
source_filename: agl-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agl.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\n- host: public.cdr.agl.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\n- host: cdr.energymadeeasy.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: agl.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n\
  \  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: energymadeeasy.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agl-energy/security/agl-energy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Gas
- Energy Retailer
- Consumer Data Right
- CDR
- Smart Metering
- Solar
- DER
- Renewables
- Energy Markets
---
