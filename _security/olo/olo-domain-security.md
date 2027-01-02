---
api_specs:
- filename: olo-webhooks-asyncapi.yml
  format: yaml
  label: Olo Webhooks
  slug: olo-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/olo/asyncapi/olo-webhooks-asyncapi.yml
- filename: olo-accounts-api-openapi.yml
  format: yaml
  label: Olo Accounts API
  slug: olo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-accounts-api-openapi.yml
- filename: olo-accruals-api-openapi.yml
  format: yaml
  label: Olo Accruals API
  slug: olo-accruals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-accruals-api-openapi.yml
- filename: olo-brand-api-openapi.yml
  format: yaml
  label: Olo Brand API
  slug: olo-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-brand-api-openapi.yml
- filename: olo-promotions-api-openapi.yml
  format: yaml
  label: Olo Promotions API
  slug: olo-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-promotions-api-openapi.yml
- filename: olo-rails-api-openapi.yml
  format: yaml
  label: Olo Rails API
  slug: olo-rails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-rails-api-openapi.yml
- filename: olo-users-api-openapi.yml
  format: yaml
  label: Olo Users API
  slug: olo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: olo.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - postman
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zendesk.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar  9 13:47:32 2027 GMT
  host: www.olo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 16 12:53:51 2027 GMT
  host: olosupport.zendesk.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:47:26 2027 GMT
  host: developer.olo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Olo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Olo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Olo
provider_slug: olo
slug: olo-domain-security
source_filename: olo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.olo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:47:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: olosupport.zendesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 12:53:51 2027 GMT\n  hsts: null\n- host: developer.olo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:47:26 2027 GMT\n  hsts: null\ndomains:\n- domain: olo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - postman\n  - stripe\n  - twilio\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/olo/security/olo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food Service
- Restaurant
- Online Ordering
- Delivery
- Point-of-Sale
- Hospitality
- Payments
- Loyalty
- Marketing
---
