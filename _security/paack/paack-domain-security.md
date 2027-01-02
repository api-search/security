---
api_specs:
- filename: paack-api-systems
  format: yaml
  label: Paack API
  slug: paack-api
  spec_type: Postman
  url: https://www.postman.com/paacklogistics/paack-apis/collection/p93tvmy/paack-api-systems
- filename: paack-check-coverage-api-openapi.yml
  format: yaml
  label: Paack Check coverage API
  slug: paack-check-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-check-coverage-api-openapi.yml
- filename: paack-generate-labels-api-openapi.yml
  format: yaml
  label: Paack Generate labels API
  slug: paack-generate-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-generate-labels-api-openapi.yml
- filename: paack-get-access-token-api-openapi.yml
  format: yaml
  label: Paack Get access token API
  slug: paack-get-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-get-access-token-api-openapi.yml
- filename: paack-manage-orders-api-openapi.yml
  format: yaml
  label: Paack Manage orders API
  slug: paack-manage-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-manage-orders-api-openapi.yml
- filename: paack-retrieve-delivery-proof-api-openapi.yml
  format: yaml
  label: Paack Retrieve delivery proof API
  slug: paack-retrieve-delivery-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-retrieve-delivery-proof-api-openapi.yml
- filename: paack-retrieve-events-history-api-openapi.yml
  format: yaml
  label: Paack Retrieve events history API
  slug: paack-retrieve-events-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-retrieve-events-history-api-openapi.yml
- filename: paack-retrieve-last-event-api-openapi.yml
  format: yaml
  label: Paack Retrieve last event API
  slug: paack-retrieve-last-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paack/openapi/paack-retrieve-last-event-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "certainly.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: paack.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - microsoft
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  4 19:59:15 2027 GMT
  host: paack.co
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: paack.readme.io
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
- cert_expires: Jan 30 14:14:01 2027 GMT
  host: api.paack.app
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paack, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Paack
provider_slug: paack
slug: paack-domain-security
source_filename: paack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paack.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:59:15 2027 GMT\n  hsts: false\n- host: paack.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.paack.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:14:01 2027 GMT\n  hsts: null\ndomains:\n- domain: paack.co\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue\
  \ \"certainly.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paack/security/paack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Logistics
- Last Mile Delivery
- Parcel Delivery
- E-Commerce
- Shipping
- Fulfillment
- Tracking
- Reverse Logistics
---
