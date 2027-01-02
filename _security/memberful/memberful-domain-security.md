---
api_specs:
- filename: memberful.postman_collection.json
  format: json
  label: Memberful Members API
  slug: memberful-members-api
  spec_type: Postman
  url: https://artifacts.apis.io/memberful/collections/memberful.postman_collection.json
- filename: memberful.postman_collection.json
  format: json
  label: Memberful Subscriptions API
  slug: memberful-subscriptions-api
  spec_type: Postman
  url: https://artifacts.apis.io/memberful/collections/memberful.postman_collection.json
- filename: memberful.postman_collection.json
  format: json
  label: Memberful Plans and Passes API
  slug: memberful-plans-api
  spec_type: Postman
  url: https://artifacts.apis.io/memberful/collections/memberful.postman_collection.json
- filename: memberful.postman_collection.json
  format: json
  label: Memberful Orders API
  slug: memberful-orders-api
  spec_type: Postman
  url: https://artifacts.apis.io/memberful/collections/memberful.postman_collection.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: memberful.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Feb 21 21:12:07 2027 GMT
  host: memberful.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 04:35:07 2027 GMT
  host: account.memberful.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Memberful Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Memberful, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Memberful
provider_slug: memberful
slug: memberful-domain-security
source_filename: memberful-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memberful.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:12:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: account.memberful.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 04:35:07 2027 GMT\n  hsts: null\ndomains:\n- domain: memberful.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memberful/security/memberful-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Membership
- Subscription
- Payments
- Creators
- GraphQL
- Patreon
---
