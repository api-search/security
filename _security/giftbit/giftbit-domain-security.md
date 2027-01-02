---
api_specs:
- filename: giftbit-brands-api-openapi.yml
  format: yaml
  label: Giftbit Brands API
  slug: giftbit-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-brands-api-openapi.yml
- filename: giftbit-campaigns-api-openapi.yml
  format: yaml
  label: Giftbit Campaigns API
  slug: giftbit-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-campaigns-api-openapi.yml
- filename: giftbit-direct-links-api-openapi.yml
  format: yaml
  label: Giftbit Direct Links API
  slug: giftbit-direct-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-direct-links-api-openapi.yml
- filename: giftbit-embedded-rewards-api-openapi.yml
  format: yaml
  label: Giftbit Embedded Rewards API
  slug: giftbit-embedded-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-embedded-rewards-api-openapi.yml
- filename: giftbit-funds-api-openapi.yml
  format: yaml
  label: Giftbit Funds API
  slug: giftbit-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-funds-api-openapi.yml
- filename: giftbit-ping-api-openapi.yml
  format: yaml
  label: Giftbit Ping API
  slug: giftbit-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-ping-api-openapi.yml
- filename: giftbit-regions-api-openapi.yml
  format: yaml
  label: Giftbit Regions API
  slug: giftbit-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-regions-api-openapi.yml
- filename: giftbit-rewards-api-openapi.yml
  format: yaml
  label: Giftbit Rewards API
  slug: giftbit-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-rewards-api-openapi.yml
- filename: giftbit-short-links-api-openapi.yml
  format: yaml
  label: Giftbit Short Links API
  slug: giftbit-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-short-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: giftbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 02:59:09 2027 GMT
  host: www.giftbit.com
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
- cert_expires: Jan 27 05:32:39 2027 GMT
  host: api.giftbit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 05:48:15 2027 GMT
  host: api-testbed.giftbit.com
  hsts: true
  hsts_max_age: 63072000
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
name: Giftbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Giftbit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Giftbit
provider_slug: giftbit
slug: giftbit-domain-security
source_filename: giftbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.giftbit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:59:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.giftbit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:32:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-testbed.giftbit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:48:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: giftbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\
  \n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/giftbit/security/giftbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gift Cards
- Digital Rewards
- Incentives
- Payments
- Reward Distribution
- Prepaid Cards
- Loyalty
- Loyalty & Incentives
---
