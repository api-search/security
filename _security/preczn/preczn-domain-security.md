---
api_specs:
- filename: preczn-bin-lookup-api-openapi.yml
  format: yaml
  label: Preczn BIN Lookup API
  slug: preczn-bin-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-bin-lookup-api-openapi.yml
- filename: preczn-boarding-domains-api-openapi.yml
  format: yaml
  label: Preczn Boarding Domains API
  slug: preczn-boarding-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-domains-api-openapi.yml
- filename: preczn-boarding-form-templates-api-openapi.yml
  format: yaml
  label: Preczn Boarding Form Templates API
  slug: preczn-boarding-form-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-form-templates-api-openapi.yml
- filename: preczn-boarding-forms-api-openapi.yml
  format: yaml
  label: Preczn Boarding Forms API
  slug: preczn-boarding-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-forms-api-openapi.yml
- filename: preczn-loans-api-openapi.yml
  format: yaml
  label: Preczn Loans API
  slug: preczn-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-loans-api-openapi.yml
- filename: preczn-merchant-contacts-api-openapi.yml
  format: yaml
  label: Preczn Merchant Contacts API
  slug: preczn-merchant-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-contacts-api-openapi.yml
- filename: preczn-merchant-locations-api-openapi.yml
  format: yaml
  label: Preczn Merchant Locations API
  slug: preczn-merchant-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-locations-api-openapi.yml
- filename: preczn-merchant-vault-api-openapi.yml
  format: yaml
  label: Preczn Merchant Vault API
  slug: preczn-merchant-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-vault-api-openapi.yml
- filename: preczn-payment-processing-api-openapi.yml
  format: yaml
  label: Preczn Payment Processing API
  slug: preczn-payment-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-payment-processing-api-openapi.yml
- filename: preczn-payment-tokens-api-openapi.yml
  format: yaml
  label: Preczn Payment Tokens API
  slug: preczn-payment-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-payment-tokens-api-openapi.yml
- filename: preczn-plans-api-openapi.yml
  format: yaml
  label: Preczn Plans API
  slug: preczn-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-plans-api-openapi.yml
- filename: preczn-requirements-template-api-openapi.yml
  format: yaml
  label: Preczn Requirements Template API
  slug: preczn-requirements-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-requirements-template-api-openapi.yml
- filename: preczn-saq-api-openapi.yml
  format: yaml
  label: Preczn SAQ API
  slug: preczn-saq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-saq-api-openapi.yml
- filename: preczn-session-management-api-openapi.yml
  format: yaml
  label: Preczn Session Management API
  slug: preczn-session-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-session-management-api-openapi.yml
- filename: preczn-token-migrations-api-openapi.yml
  format: yaml
  label: Preczn Token Migrations API
  slug: preczn-token-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-token-migrations-api-openapi.yml
- filename: preczn-webhooks-api-api-openapi.yml
  format: yaml
  label: Preczn Webhooks API
  slug: preczn-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-webhooks-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@preczn.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: preczn.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jul  5 20:45:59 2027 GMT
  host: www.preczn.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Preczn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Preczn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Preczn
provider_slug: preczn
slug: preczn-domain-security
source_filename: preczn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.preczn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  5 20:45:59 2027 GMT\n  hsts: null\ndomains:\n- domain: preczn.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@preczn.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preczn/security/preczn-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Data
- Technology
- Platform
---
