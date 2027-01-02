---
api_specs:
- filename: qgiv-account-settings-api-openapi.yml
  format: yaml
  label: Qgiv Account Settings API
  slug: qgiv-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-account-settings-api-openapi.yml
- filename: qgiv-custom-amounts-api-openapi.yml
  format: yaml
  label: Qgiv Custom Amounts API
  slug: qgiv-custom-amounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-custom-amounts-api-openapi.yml
- filename: qgiv-custom-fields-api-openapi.yml
  format: yaml
  label: Qgiv Custom Fields API
  slug: qgiv-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-custom-fields-api-openapi.yml
- filename: qgiv-events-api-openapi.yml
  format: yaml
  label: Qgiv Events API
  slug: qgiv-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-events-api-openapi.yml
- filename: qgiv-mappings-api-openapi.yml
  format: yaml
  label: Qgiv Mappings API
  slug: qgiv-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-mappings-api-openapi.yml
- filename: qgiv-recurring-api-openapi.yml
  format: yaml
  label: Qgiv Recurring API
  slug: qgiv-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-recurring-api-openapi.yml
- filename: qgiv-refunds-api-openapi.yml
  format: yaml
  label: Qgiv Refunds API
  slug: qgiv-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-refunds-api-openapi.yml
- filename: qgiv-registrations-api-openapi.yml
  format: yaml
  label: Qgiv Registrations API
  slug: qgiv-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-registrations-api-openapi.yml
- filename: qgiv-statements-api-openapi.yml
  format: yaml
  label: Qgiv Statements API
  slug: qgiv-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-statements-api-openapi.yml
- filename: qgiv-transactions-api-openapi.yml
  format: yaml
  label: Qgiv Transactions API
  slug: qgiv-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qgiv/openapi/qgiv-transactions-api-openapi.yml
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
  domain: qgiv.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - slack
hosts:
- cert_expires: Feb 21 20:46:35 2027 GMT
  host: www.qgiv.com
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
- cert_expires: Jun 11 05:25:31 2027 GMT
  host: secure.qgiv.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qgiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qgiv, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Qgiv
provider_slug: qgiv
slug: qgiv-domain-security
source_filename: qgiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qgiv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 20:46:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: secure.qgiv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:25:31 2027 GMT\n  hsts: null\ndomains:\n- domain: qgiv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qgiv/security/qgiv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Non-Profit
- Fundraising
- Donations
- Payments
- Peer-to-Peer
- Event
- Bloomerang
---
