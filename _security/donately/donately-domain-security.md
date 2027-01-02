---
api_specs:
- filename: donately-accounts-api-openapi.yml
  format: yaml
  label: Donately Accounts API
  slug: donately-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donately/openapi/donately-accounts-api-openapi.yml
- filename: donately-campaigns-api-openapi.yml
  format: yaml
  label: Donately Campaigns API
  slug: donately-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donately/openapi/donately-campaigns-api-openapi.yml
- filename: donately-donations-api-openapi.yml
  format: yaml
  label: Donately Donations API
  slug: donately-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donately/openapi/donately-donations-api-openapi.yml
- filename: donately-fundraisers-api-openapi.yml
  format: yaml
  label: Donately Fundraisers API
  slug: donately-fundraisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donately/openapi/donately-fundraisers-api-openapi.yml
- filename: donately-people-api-openapi.yml
  format: yaml
  label: Donately People API
  slug: donately-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donately/openapi/donately-people-api-openapi.yml
- filename: donately-subscriptions-api-openapi.yml
  format: yaml
  label: Donately Subscriptions API
  slug: donately-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donately/openapi/donately-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: donately.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - postman
  - stripe
hosts:
- cert_expires: Feb 13 04:48:35 2027 GMT
  host: www.donately.com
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
- host: developer.donately.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: api.donately.com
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
name: Donately Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Donately, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Donately
provider_slug: donately
slug: donately-domain-security
source_filename: donately-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.donately.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:48:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.donately.com\n  https_record:\n    present: false\n  https: false\n- host: api.donately.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: donately.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/donately/security/donately-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fundraising
- Donations
- Non-Profit
- Payments
- Donor Management
- Recurring Giving
---
