---
api_specs:
- filename: withreach-transaction-details-api-openapi.yml
  format: yaml
  label: Transaction Details API
  slug: transaction-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-transaction-details-api-openapi.yml
- filename: withreach-get-api-openapi.yml
  format: yaml
  label: Reach GET API
  slug: withreach-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-get-api-openapi.yml
- filename: withreach-order-api-openapi.yml
  format: yaml
  label: Reach Order API
  slug: withreach-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-order-api-openapi.yml
- filename: withreach-post-api-openapi.yml
  format: yaml
  label: Reach POST API
  slug: withreach-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-post-api-openapi.yml
- filename: withreach-quote-api-openapi.yml
  format: yaml
  label: Reach Quote API
  slug: withreach-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-quote-api-openapi.yml
- filename: withreach-session-api-openapi.yml
  format: yaml
  label: Reach Session API
  slug: withreach-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-session-api-openapi.yml
- filename: withreach-reach-checkout-api-openapi.yml
  format: yaml
  label: Reach GET API
  slug: withreach-reach-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-reach-checkout-api-openapi.yml
- filename: withreach-reach-s-drop-in-api-openapi.yml
  format: yaml
  label: Reach Session API
  slug: withreach-reach-s-drop-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-reach-s-drop-in-api-openapi.yml
- filename: withreach-tax-quote-api-openapi.yml
  format: yaml
  label: Reach Tax Quote API
  slug: withreach-tax-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withreach/openapi/withreach-tax-quote-api-openapi.yml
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
  domain: withreach.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - zendesk
hosts:
- cert_expires: Feb 23 19:08:44 2027 GMT
  host: www.withreach.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 18:35:21 2027 GMT
  host: docs.withreach.com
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
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.withreach.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reach Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reach, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reach
provider_slug: withreach
slug: withreach-domain-security
source_filename: withreach-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.withreach.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:08:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.withreach.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:35:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.withreach.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: withreach.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - zendesk\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withreach/security/withreach-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Tax
- Compliance
- E-Commerce
- Merchant of Record
---
