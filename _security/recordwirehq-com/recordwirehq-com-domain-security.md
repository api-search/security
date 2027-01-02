---
api_specs:
- filename: recordwirehq-com-businesses-api-openapi.yml
  format: yaml
  label: Recordwire Businesses API
  slug: recordwirehq-com-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-businesses-api-openapi.yml
- filename: recordwirehq-com-events-api-openapi.yml
  format: yaml
  label: Recordwire Events API
  slug: recordwirehq-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-events-api-openapi.yml
- filename: recordwirehq-com-sources-api-openapi.yml
  format: yaml
  label: Recordwire Sources API
  slug: recordwirehq-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-sources-api-openapi.yml
- filename: recordwirehq-com-subscriptions-api-openapi.yml
  format: yaml
  label: Recordwire Subscriptions API
  slug: recordwirehq-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-subscriptions-api-openapi.yml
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
  domain: recordwirehq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 17:57:46 2027 GMT
  host: recordwirehq.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 17:55:45 2027 GMT
  host: api.recordwirehq.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Recordwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recordwire, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Recordwire
provider_slug: recordwirehq-com
slug: recordwirehq-com-domain-security
source_filename: recordwirehq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recordwirehq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:57:46 2027 GMT\n  hsts: false\n- host: api.recordwirehq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:55:45 2027 GMT\n  hsts: null\ndomains:\n- domain: recordwirehq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recordwirehq-com/security/recordwirehq-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Business Data
- Company Formation
- Webhook
- Market Intelligence
- KYB
- State Records
---
