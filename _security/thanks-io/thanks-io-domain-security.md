---
api_specs:
- filename: thanks-io-creatives-library-api-openapi.yml
  format: yaml
  label: Thanks.io Creatives Library API
  slug: thanks-io-creatives-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-creatives-library-api-openapi.yml
- filename: thanks-io-dynamic-images-api-openapi.yml
  format: yaml
  label: Thanks.io Dynamic Images API
  slug: thanks-io-dynamic-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-dynamic-images-api-openapi.yml
- filename: thanks-io-giftcards-api-openapi.yml
  format: yaml
  label: Thanks.io Giftcards API
  slug: thanks-io-giftcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-giftcards-api-openapi.yml
- filename: thanks-io-handwriting-styles-api-openapi.yml
  format: yaml
  label: Thanks.io Handwriting Styles API
  slug: thanks-io-handwriting-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-handwriting-styles-api-openapi.yml
- filename: thanks-io-image-templates-api-openapi.yml
  format: yaml
  label: Thanks.io Image Templates API
  slug: thanks-io-image-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-image-templates-api-openapi.yml
- filename: thanks-io-mailing-lists-api-openapi.yml
  format: yaml
  label: Thanks.io Mailing Lists API
  slug: thanks-io-mailing-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-mailing-lists-api-openapi.yml
- filename: thanks-io-message-templates-api-openapi.yml
  format: yaml
  label: Thanks.io Message Templates API
  slug: thanks-io-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-message-templates-api-openapi.yml
- filename: thanks-io-order-estimates-api-openapi.yml
  format: yaml
  label: Thanks.io Order Estimates API
  slug: thanks-io-order-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-order-estimates-api-openapi.yml
- filename: thanks-io-orders-api-openapi.yml
  format: yaml
  label: Thanks.io Orders API
  slug: thanks-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-orders-api-openapi.yml
- filename: thanks-io-recipients-api-openapi.yml
  format: yaml
  label: Thanks.io Recipients API
  slug: thanks-io-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-recipients-api-openapi.yml
- filename: thanks-io-send-mailer-api-openapi.yml
  format: yaml
  label: Thanks.io Send Mailer API
  slug: thanks-io-send-mailer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-send-mailer-api-openapi.yml
- filename: thanks-io-webhook-events-api-openapi.yml
  format: yaml
  label: Thanks.io Webhook Events API
  slug: thanks-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-webhook-events-api-openapi.yml
- filename: thanks-io-webhooks-api-openapi.yml
  format: yaml
  label: Thanks.io Webhooks API
  slug: thanks-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-webhooks-api-openapi.yml
- filename: thanks-io-subaccounts-api-openapi.yml
  format: yaml
  label: Thanks.io Subaccounts API
  slug: thanks-io-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanks-io/openapi/thanks-io-subaccounts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thanks.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - postman
hosts:
- cert_expires: Mar  6 23:48:02 2027 GMT
  host: thanks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 22:27:37 2027 GMT
  host: docs.thanks.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 17 05:08:31 2027 GMT
  host: api.thanks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Thanks.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thanks.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Thanks.io
provider_slug: thanks-io
slug: thanks-io-domain-security
source_filename: thanks-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thanks.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:48:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.thanks.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:27:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.thanks.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 05:08:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thanks.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue\
  \ \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thanks-io/security/thanks-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Direct Mail
- Automation
---
