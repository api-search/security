---
api_specs:
- filename: iwoca-application-api-openapi.yml
  format: yaml
  label: Iwoca Application API
  slug: iwoca-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-application-api-openapi.yml
- filename: iwoca-authentication-check-api-openapi.yml
  format: yaml
  label: Iwoca Authentication Check API
  slug: iwoca-authentication-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-authentication-check-api-openapi.yml
- filename: iwoca-customer-api-openapi.yml
  format: yaml
  label: Iwoca Customer API
  slug: iwoca-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-customer-api-openapi.yml
- filename: iwoca-developer-portal-api-openapi.yml
  format: yaml
  label: Iwoca Developer Portal API
  slug: iwoca-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-developer-portal-api-openapi.yml
- filename: iwoca-documents-api-openapi.yml
  format: yaml
  label: Iwoca Documents API
  slug: iwoca-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-documents-api-openapi.yml
- filename: iwoca-eligibility-check-api-openapi.yml
  format: yaml
  label: Iwoca Eligibility check API
  slug: iwoca-eligibility-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-eligibility-check-api-openapi.yml
- filename: iwoca-funding-account-details-api-openapi.yml
  format: yaml
  label: Iwoca Funding Account Details API
  slug: iwoca-funding-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-funding-account-details-api-openapi.yml
- filename: iwoca-fundings-api-openapi.yml
  format: yaml
  label: Iwoca Fundings API
  slug: iwoca-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-fundings-api-openapi.yml
- filename: iwoca-introducers-api-openapi.yml
  format: yaml
  label: Iwoca Introducers API
  slug: iwoca-introducers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-introducers-api-openapi.yml
- filename: iwoca-login-link-api-openapi.yml
  format: yaml
  label: Iwoca Login Link API
  slug: iwoca-login-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-login-link-api-openapi.yml
- filename: iwoca-offers-api-openapi.yml
  format: yaml
  label: Iwoca Offers API
  slug: iwoca-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-offers-api-openapi.yml
- filename: iwoca-prequalification-api-openapi.yml
  format: yaml
  label: Iwoca Prequalification API
  slug: iwoca-prequalification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-prequalification-api-openapi.yml
- filename: iwoca-repayment-schedule-api-openapi.yml
  format: yaml
  label: Iwoca Repayment Schedule API
  slug: iwoca-repayment-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-repayment-schedule-api-openapi.yml
- filename: iwoca-sandbox-api-openapi.yml
  format: yaml
  label: Iwoca Sandbox API
  slug: iwoca-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-sandbox-api-openapi.yml
- filename: iwoca-select-api-openapi.yml
  format: yaml
  label: Iwoca Select API
  slug: iwoca-select-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-select-api-openapi.yml
- filename: iwoca-webhook-management-api-openapi.yml
  format: yaml
  label: Iwoca Webhook Management API
  slug: iwoca-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-webhook-management-api-openapi.yml
- filename: iwoca-webhooks-api-openapi.yml
  format: yaml
  label: Iwoca Webhooks API
  slug: iwoca-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-webhooks-api-openapi.yml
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
  dnssec_validated: false
  domain: iwoca.co.uk
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iwoca-dev.co.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.iwoca.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: lending-api-docs.iwoca.co.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: stage.iwoca-dev.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Iwoca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Iwoca, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Iwoca
provider_slug: iwoca
slug: iwoca-domain-security
source_filename: iwoca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iwoca.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lending-api-docs.iwoca.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: false\n- host: stage.iwoca-dev.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iwoca.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: iwoca-dev.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iwoca/security/iwoca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Small Business
- Loans
- Credit Cards
- United Kingdom
---
