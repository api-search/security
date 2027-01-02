---
api_specs:
- filename: certn-applications-api-openapi.yml
  format: yaml
  label: Certn Applications API
  slug: certn-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certn/openapi/certn-applications-api-openapi.yml
- filename: certn-checks-api-openapi.yml
  format: yaml
  label: Certn Checks API
  slug: certn-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certn/openapi/certn-checks-api-openapi.yml
- filename: certn-packages-api-openapi.yml
  format: yaml
  label: Certn Packages API
  slug: certn-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certn/openapi/certn-packages-api-openapi.yml
- filename: certn-reports-api-openapi.yml
  format: yaml
  label: Certn Reports API
  slug: certn-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certn/openapi/certn-reports-api-openapi.yml
- filename: certn-teams-and-users-api-openapi.yml
  format: yaml
  label: Certn Teams and Users API
  slug: certn-teams-and-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certn/openapi/certn-teams-and-users-api-openapi.yml
- filename: certn-webhooks-api-openapi.yml
  format: yaml
  label: Certn Webhooks API
  slug: certn-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certn/openapi/certn-webhooks-api-openapi.yml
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
  domain: certn.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - slack
  - stripe
hosts:
- cert_expires: Feb 19 02:36:36 2027 GMT
  host: certn.co
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 25 20:06:44 2027 GMT
  host: docs.certn.co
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
- cert_expires: Feb 19 02:36:36 2027 GMT
  host: api.certn.co
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Certn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Certn, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Certn
provider_slug: certn
slug: certn-domain-security
source_filename: certn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: certn.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:36:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.certn.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:06:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.certn.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:36:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: certn.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/certn/security/certn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Background Checks
- Identity Verification
- Criminal Record Check
- Screening
- Human Resources
- Compliance
- Trust and Safety
---
