---
api_specs:
- filename: laka-accounts-api-openapi.yml
  format: yaml
  label: Laka Accounts API
  slug: laka-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-accounts-api-openapi.yml
- filename: laka-claims-api-openapi.yml
  format: yaml
  label: Laka Claims API
  slug: laka-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-claims-api-openapi.yml
- filename: laka-deeplinks-api-openapi.yml
  format: yaml
  label: Laka Deeplinks API
  slug: laka-deeplinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-deeplinks-api-openapi.yml
- filename: laka-fleets-api-openapi.yml
  format: yaml
  label: Laka Fleets API
  slug: laka-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-fleets-api-openapi.yml
- filename: laka-policies-api-openapi.yml
  format: yaml
  label: Laka Policies API
  slug: laka-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-policies-api-openapi.yml
- filename: laka-quote-api-openapi.yml
  format: yaml
  label: Laka Quote API
  slug: laka-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-quote-api-openapi.yml
- filename: laka-quotes-api-openapi.yml
  format: yaml
  label: Laka Quotes API
  slug: laka-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-quotes-api-openapi.yml
- filename: laka-reporting-api-openapi.yml
  format: yaml
  label: Laka Reporting API
  slug: laka-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-reporting-api-openapi.yml
- filename: laka-tasks-api-openapi.yml
  format: yaml
  label: Laka Tasks API
  slug: laka-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-tasks-api-openapi.yml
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
  dnssec_validated: false
  domain: laka.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Jun 23 13:31:47 2027 GMT
  host: laka.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 14:59:52 2027 GMT
  host: docs.laka.co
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
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api-gb.app.laka.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Laka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Laka, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Laka
provider_slug: laka
slug: laka-domain-security
source_filename: laka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: laka.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 13:31:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.laka.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:59:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-gb.app.laka.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: laka.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laka/security/laka-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Insurtech
- Cycling
- Micromobility
- Bicycle Insurance
- Claims
- Policies
- Quotes
- Embedded Insurance
- Europe
---
