---
api_specs:
- filename: tabit-openapi.yml
  format: yaml
  label: Tabit Orders API
  slug: tabit-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabit/openapi/_original/tabit-openapi.yml
- filename: tabit-openapi.yml
  format: yaml
  label: Tabit Menu API
  slug: tabit-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabit/openapi/_original/tabit-openapi.yml
- filename: tabit-openapi.yml
  format: yaml
  label: Tabit Reservations API
  slug: tabit-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabit/openapi/_original/tabit-openapi.yml
- filename: tabit-openapi.yml
  format: yaml
  label: Tabit Payments API
  slug: tabit-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabit/openapi/_original/tabit-openapi.yml
- filename: tabit-openapi.yml
  format: yaml
  label: Tabit Integrations API
  slug: tabit-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabit/openapi/_original/tabit-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tabit.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Feb  8 15:49:20 2027 GMT
  host: www.tabit.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:44:42 2027 GMT
  host: support-us.tabit.cloud
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tabit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tabit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tabit
provider_slug: tabit
slug: tabit-domain-security
source_filename: tabit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tabit.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:49:20 2027 GMT\n  hsts: false\n- host: support-us.tabit.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:44:42 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: tabit.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tabit/security/tabit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Point-of-Sale
- Hospitality
- Ordering
- Payments
---
