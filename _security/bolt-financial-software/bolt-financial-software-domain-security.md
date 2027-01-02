---
api_specs:
- filename: bolt-financial-software-account-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Account API
  slug: bolt-financial-software-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-account-api-openapi.yml
- filename: bolt-financial-software-configuration-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Configuration API
  slug: bolt-financial-software-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-configuration-api-openapi.yml
- filename: bolt-financial-software-oauth-api-openapi.yml
  format: yaml
  label: Bolt Financial Software OAuth API
  slug: bolt-financial-software-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-oauth-api-openapi.yml
- filename: bolt-financial-software-orders-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Orders API
  slug: bolt-financial-software-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-orders-api-openapi.yml
- filename: bolt-financial-software-statements-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Statements API
  slug: bolt-financial-software-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-statements-api-openapi.yml
- filename: bolt-financial-software-testing-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Testing API
  slug: bolt-financial-software-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-testing-api-openapi.yml
- filename: bolt-financial-software-transactions-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Transactions API
  slug: bolt-financial-software-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-transactions-api-openapi.yml
- filename: bolt-financial-software-webhooks-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Webhooks API
  slug: bolt-financial-software-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-webhooks-api-openapi.yml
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
  domain: boltapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bolt.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 09:19:24 2027 GMT
  host: boltapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 00:22:23 2027 GMT
  host: help.boltapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.bolt.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bolt Financial Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bolt Financial Software, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bolt Financial Software
provider_slug: bolt-financial-software
slug: bolt-financial-software-domain-security
source_filename: bolt-financial-software-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boltapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:19:24 2027 GMT\n  hsts: null\n- host: help.boltapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:22:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bolt.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: boltapp.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bolt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bolt-financial-software/security/bolt-financial-software-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Checkout
- Fraud Prevention
---
