---
api_specs:
- filename: subbly-cart-api-openapi.yml
  format: yaml
  label: Subbly Cart API
  slug: subbly-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subbly/openapi/subbly-cart-api-openapi.yml
- filename: subbly-customers-api-openapi.yml
  format: yaml
  label: Subbly Customers API
  slug: subbly-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subbly/openapi/subbly-customers-api-openapi.yml
- filename: subbly-products-api-openapi.yml
  format: yaml
  label: Subbly Products API
  slug: subbly-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subbly/openapi/subbly-products-api-openapi.yml
- filename: subbly-subscriptions-api-openapi.yml
  format: yaml
  label: Subbly Subscriptions API
  slug: subbly-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subbly/openapi/subbly-subscriptions-api-openapi.yml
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
  domain: subbly.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: subbly.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 05:40:24 2027 GMT
  host: www.subbly.co
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 21:03:44 2027 GMT
  host: www.subbly.dev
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
- cert_expires: Feb 11 21:03:40 2027 GMT
  host: docs.subbly.dev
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
name: Subbly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subbly, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Subbly
provider_slug: subbly
slug: subbly-domain-security
source_filename: subbly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.subbly.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:40:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: www.subbly.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:03:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.subbly.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:03:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: subbly.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: subbly.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subbly/security/subbly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Subscription
- Subscription Commerce
- E-Commerce
- Subscription Box
- Recurring Billing
- Headless Commerce
- SDK
- Webhook
---
