---
api_specs:
- filename: plastiq-billers-api-openapi.yml
  format: yaml
  label: Plastiq Billers API
  slug: plastiq-billers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-billers-api-openapi.yml
- filename: plastiq-categories-api-openapi.yml
  format: yaml
  label: Plastiq Categories API
  slug: plastiq-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-categories-api-openapi.yml
- filename: plastiq-clientsecrets-api-openapi.yml
  format: yaml
  label: Plastiq Client Secrets API
  slug: plastiq-clientsecrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-clientsecrets-api-openapi.yml
- filename: plastiq-documents-api-openapi.yml
  format: yaml
  label: Plastiq Documents API
  slug: plastiq-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-documents-api-openapi.yml
- filename: plastiq-payers-api-openapi.yml
  format: yaml
  label: Plastiq Payers API
  slug: plastiq-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-payers-api-openapi.yml
- filename: plastiq-payment-methods-api-openapi.yml
  format: yaml
  label: Plastiq Payment Methods API
  slug: plastiq-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-payment-methods-api-openapi.yml
- filename: plastiq-payments-api-openapi.yml
  format: yaml
  label: Plastiq Payments API
  slug: plastiq-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-payments-api-openapi.yml
- filename: plastiq-recipients-api-openapi.yml
  format: yaml
  label: Plastiq Recipients API
  slug: plastiq-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-recipients-api-openapi.yml
- filename: plastiq-webhooks-notifications-api-openapi.yml
  format: yaml
  label: Plastiq Webhooks Notifications API
  slug: plastiq-webhooks-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-webhooks-notifications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild "pki.goog"
  - 128 issuewild "sectigo.com"
  - 128 issuewild "trust-provider.com"
  - 128 issuewild "www.digicert.com"
  - 128 iodef "mailto:abuse@pps.io"
  - 128 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plastiq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - twilio
hosts:
- cert_expires: Jan 21 17:03:10 2027 GMT
  host: plastiq.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plastiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plastiq, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Plastiq
provider_slug: plastiq
slug: plastiq-domain-security
source_filename: plastiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plastiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:03:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\ndomains:\n- domain: plastiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"pki.goog\"\n  - 128 issuewild \"sectigo.com\"\n  - 128 issuewild \"trust-provider.com\"\n  - 128 issuewild \"www.digicert.com\"\n  - 128 iodef \"mailto:abuse@pps.io\"\n  - 128 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plastiq/security/plastiq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- B2B
- Fintech
- Business
---
