---
api_specs:
- filename: finmid-beta-endpoints-api-openapi.yml
  format: yaml
  label: Finmid Beta Endpoints API
  slug: finmid-beta-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-beta-endpoints-api-openapi.yml
- filename: finmid-business-api-openapi.yml
  format: yaml
  label: Finmid Business API
  slug: finmid-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-business-api-openapi.yml
- filename: finmid-buyer-api-openapi.yml
  format: yaml
  label: Finmid Buyer API
  slug: finmid-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-buyer-api-openapi.yml
- filename: finmid-capital-max-api-openapi.yml
  format: yaml
  label: Finmid Capital Max API
  slug: finmid-capital-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-capital-max-api-openapi.yml
- filename: finmid-csp-financial-document-api-openapi.yml
  format: yaml
  label: Finmid CSP Financial Document API
  slug: finmid-csp-financial-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-csp-financial-document-api-openapi.yml
- filename: finmid-document-api-openapi.yml
  format: yaml
  label: Finmid Document API
  slug: finmid-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-document-api-openapi.yml
- filename: finmid-funding-api-openapi.yml
  format: yaml
  label: Finmid Funding API
  slug: finmid-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-funding-api-openapi.yml
- filename: finmid-funding-application-api-openapi.yml
  format: yaml
  label: Finmid Funding Application API
  slug: finmid-funding-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-funding-application-api-openapi.yml
- filename: finmid-incoming-webhook-api-openapi.yml
  format: yaml
  label: Finmid Incoming Webhook API
  slug: finmid-incoming-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-incoming-webhook-api-openapi.yml
- filename: finmid-offer-api-openapi.yml
  format: yaml
  label: Finmid Offer API
  slug: finmid-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-offer-api-openapi.yml
- filename: finmid-offer-group-api-openapi.yml
  format: yaml
  label: Finmid Offer Group API
  slug: finmid-offer-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-offer-group-api-openapi.yml
- filename: finmid-onboarding-api-openapi.yml
  format: yaml
  label: Finmid Onboarding API
  slug: finmid-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-onboarding-api-openapi.yml
- filename: finmid-payment-api-openapi.yml
  format: yaml
  label: Finmid Payment API
  slug: finmid-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-payment-api-openapi.yml
- filename: finmid-payment-request-api-openapi.yml
  format: yaml
  label: Finmid Payment Request API
  slug: finmid-payment-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-payment-request-api-openapi.yml
- filename: finmid-sales-statements-api-openapi.yml
  format: yaml
  label: Finmid Sales statements API
  slug: finmid-sales-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-sales-statements-api-openapi.yml
- filename: finmid-seller-api-openapi.yml
  format: yaml
  label: Finmid Seller API
  slug: finmid-seller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-seller-api-openapi.yml
- filename: finmid-simulation-api-openapi.yml
  format: yaml
  label: Finmid Simulation API
  slug: finmid-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-simulation-api-openapi.yml
- filename: finmid-tasks-api-openapi.yml
  format: yaml
  label: Finmid Tasks API
  slug: finmid-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finmid/openapi/finmid-tasks-api-openapi.yml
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
  domain: finmid.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - twilio
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.finmid.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 15:36:14 2027 GMT
  host: docs.finmid.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 00:20:28 2027 GMT
  host: api.finmid.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Finmid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finmid, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Finmid
provider_slug: finmid
slug: finmid-domain-security
source_filename: finmid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.finmid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: docs.finmid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 15:36:14 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: api.finmid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 00:20:28 2027 GMT\n  hsts: null\ndomains:\n- domain: finmid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/finmid/security/finmid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Embedded Finance
- Embedded Lending
- B2B Payments
- Fintech
- Lending
- Capital
- Financing
- Payments
- Marketplace
---
