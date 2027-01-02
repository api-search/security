---
api_specs:
- filename: typeform-asyncapi.yml
  format: yaml
  label: Typeform Webhooks API
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/typeform/asyncapi/typeform-asyncapi.yml
- filename: typeform-forms-api-openapi.yml
  format: yaml
  label: Typeform Forms API
  slug: typeform-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeform/openapi/typeform-forms-api-openapi.yml
- filename: typeform-images-api-openapi.yml
  format: yaml
  label: Typeform Images API
  slug: typeform-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeform/openapi/typeform-images-api-openapi.yml
- filename: typeform-themes-api-openapi.yml
  format: yaml
  label: Typeform Themes API
  slug: typeform-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeform/openapi/typeform-themes-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:security@typeform.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: typeform.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: www.typeform.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.typeform.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: embed.typeform.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Typeform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Typeform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Typeform
provider_slug: typeform
slug: typeform-domain-security
source_filename: typeform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.typeform.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: false\n- host: api.typeform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\n- host: embed.typeform.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: typeform.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@typeform.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/typeform/security/typeform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Surveys
- Lead Capture
- Software-as-a-Service
- Webhook
- Embed
---
