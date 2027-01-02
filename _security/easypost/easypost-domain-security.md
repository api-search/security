---
api_specs:
- filename: easypost-webhooks-asyncapi.yml
  format: yaml
  label: EasyPost Webhooks API
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/easypost/asyncapi/easypost-webhooks-asyncapi.yml
- filename: easypost-addresses-api-openapi.yml
  format: yaml
  label: EasyPost Addresses API
  slug: easypost-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easypost/openapi/easypost-addresses-api-openapi.yml
- filename: easypost-parcels-api-openapi.yml
  format: yaml
  label: EasyPost Parcels API
  slug: easypost-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easypost/openapi/easypost-parcels-api-openapi.yml
- filename: easypost-refunds-api-openapi.yml
  format: yaml
  label: EasyPost Refunds API
  slug: easypost-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easypost/openapi/easypost-refunds-api-openapi.yml
- filename: easypost-reports-api-openapi.yml
  format: yaml
  label: EasyPost Reports API
  slug: easypost-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easypost/openapi/easypost-reports-api-openapi.yml
- filename: easypost-shipments-api-openapi.yml
  format: yaml
  label: EasyPost Shipments API
  slug: easypost-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easypost/openapi/easypost-shipments-api-openapi.yml
- filename: easypost-trackers-api-openapi.yml
  format: yaml
  label: EasyPost Trackers API
  slug: easypost-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easypost/openapi/easypost-trackers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:webmaster@easypost.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: easypost.com
  mta_sts: false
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
  - stripe
  - twilio
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.easypost.com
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
- cert_expires: Jan 20 23:59:59 2027 GMT
  host: docs.easypost.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 23:59:59 2027 GMT
  host: api.easypost.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EasyPost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EasyPost, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EasyPost
provider_slug: easypost
slug: easypost-domain-security
source_filename: easypost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.easypost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.easypost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.easypost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: easypost.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:webmaster@easypost.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easypost/security/easypost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Shipping
- Logistics
- Multi-Carrier
- Tracking
- Labels
- Insurance
---
