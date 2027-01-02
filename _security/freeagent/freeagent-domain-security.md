---
api_specs:
- filename: postman-freeagent-api-collection
  format: yaml
  label: FreeAgent REST API
  slug: rest-api
  spec_type: Postman
  url: https://github.com/fac/postman-freeagent-api-collection
- filename: freeagent-contacts-api-openapi.yml
  format: yaml
  label: FreeAgent Contacts API
  slug: freeagent-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freeagent/openapi/freeagent-contacts-api-openapi.yml
- filename: freeagent-invoices-api-openapi.yml
  format: yaml
  label: FreeAgent Invoices API
  slug: freeagent-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freeagent/openapi/freeagent-invoices-api-openapi.yml
- filename: freeagent-bank-accounts-api-openapi.yml
  format: yaml
  label: FreeAgent Bank Accounts API
  slug: freeagent-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freeagent/openapi/freeagent-bank-accounts-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@freeagent.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freeagent.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: May 18 23:59:59 2027 GMT
  host: www.freeagent.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: dev.freeagent.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.freeagent.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FreeAgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreeAgent, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FreeAgent
provider_slug: freeagent
slug: freeagent-domain-security
source_filename: freeagent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freeagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: false\n- host: dev.freeagent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.freeagent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: freeagent.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@freeagent.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freeagent/security/freeagent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Small Business
- Invoicing
- Bookkeeping
- Expenses
- Payroll
- VAT
- HMRC
- Making Tax Digital
---
