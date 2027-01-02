---
api_specs:
- filename: marsello-account-api-openapi.yml
  format: yaml
  label: Marsello Account API
  slug: marsello-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-account-api-openapi.yml
- filename: marsello-activities-api-openapi.yml
  format: yaml
  label: Marsello Activities API
  slug: marsello-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-activities-api-openapi.yml
- filename: marsello-apps-api-openapi.yml
  format: yaml
  label: Marsello Apps API
  slug: marsello-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-apps-api-openapi.yml
- filename: marsello-checkins-api-openapi.yml
  format: yaml
  label: Marsello Check Ins API
  slug: marsello-checkins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-checkins-api-openapi.yml
- filename: marsello-customerdisplayactivecustomer-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Active Customer API
  slug: marsello-customerdisplayactivecustomer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplayactivecustomer-api-openapi.yml
- filename: marsello-customerdisplaysettings-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Settings API
  slug: marsello-customerdisplaysettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplaysettings-api-openapi.yml
- filename: marsello-customers-api-openapi.yml
  format: yaml
  label: Marsello Customers API
  slug: marsello-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customers-api-openapi.yml
- filename: marsello-devices-api-openapi.yml
  format: yaml
  label: Marsello Devices API
  slug: marsello-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-devices-api-openapi.yml
- filename: marsello-orderdumps-api-openapi.yml
  format: yaml
  label: Marsello Order Dumps API
  slug: marsello-orderdumps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orderdumps-api-openapi.yml
- filename: marsello-orders-api-openapi.yml
  format: yaml
  label: Marsello Orders API
  slug: marsello-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orders-api-openapi.yml
- filename: marsello-rewards-api-openapi.yml
  format: yaml
  label: Marsello Rewards API
  slug: marsello-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-rewards-api-openapi.yml
- filename: marsello-stores-api-openapi.yml
  format: yaml
  label: Marsello Stores API
  slug: marsello-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-stores-api-openapi.yml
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
  domain: marsello.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 24 22:25:02 2027 GMT
  host: marsello.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: marsello.readme.io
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
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: api.marsello.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Marsello Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marsello, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Marsello
provider_slug: marsello
slug: marsello-domain-security
source_filename: marsello-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marsello.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:25:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: marsello.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.marsello.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: marsello.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marsello/security/marsello-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Loyalty
- Marketing
- Retail
- Hospitality
---
