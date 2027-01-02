---
api_specs:
- filename: gov-uk-pay-agreements-api-openapi.yml
  format: yaml
  label: GOV.UK Pay Agreements API
  slug: gov-uk-pay-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-pay/openapi/gov-uk-pay-agreements-api-openapi.yml
- filename: gov-uk-pay-authorise-card-payments-api-openapi.yml
  format: yaml
  label: GOV.UK Pay Authorise card payments API
  slug: gov-uk-pay-authorise-card-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-pay/openapi/gov-uk-pay-authorise-card-payments-api-openapi.yml
- filename: gov-uk-pay-card-payments-api-openapi.yml
  format: yaml
  label: GOV.UK Pay Card payments API
  slug: gov-uk-pay-card-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-pay/openapi/gov-uk-pay-card-payments-api-openapi.yml
- filename: gov-uk-pay-disputes-api-openapi.yml
  format: yaml
  label: GOV.UK Pay Disputes API
  slug: gov-uk-pay-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-pay/openapi/gov-uk-pay-disputes-api-openapi.yml
- filename: gov-uk-pay-refunding-card-payments-api-openapi.yml
  format: yaml
  label: GOV.UK Pay Refunding card payments API
  slug: gov-uk-pay-refunding-card-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-pay/openapi/gov-uk-pay-refunding-card-payments-api-openapi.yml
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
  domain: service.gov.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 05:42:18 2027 GMT
  host: docs.payments.service.gov.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: publicapi.payments.service.gov.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GOV.UK Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GOV.UK Pay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GOV.UK Pay
provider_slug: gov-uk-pay
slug: gov-uk-pay-domain-security
source_filename: gov-uk-pay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.payments.service.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 05:42:18 2027 GMT\n  hsts: false\n- host: publicapi.payments.service.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: service.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gov-uk-pay/security/gov-uk-pay-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Government
- United Kingdom
- Public Sector
- REST
- PCI DSS
- Refunds
- Recurring Payments
- Webhook
---
