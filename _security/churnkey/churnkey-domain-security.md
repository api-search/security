---
api_specs:
- filename: churnkey-billing-contacts-api-openapi.yml
  format: yaml
  label: Churnkey Billing Contacts API
  slug: churnkey-billing-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/churnkey/openapi/churnkey-billing-contacts-api-openapi.yml
- filename: churnkey-customers-api-openapi.yml
  format: yaml
  label: Churnkey Customers API
  slug: churnkey-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/churnkey/openapi/churnkey-customers-api-openapi.yml
- filename: churnkey-data-subject-requests-api-openapi.yml
  format: yaml
  label: Churnkey Data Subject Requests API
  slug: churnkey-data-subject-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/churnkey/openapi/churnkey-data-subject-requests-api-openapi.yml
- filename: churnkey-events-api-openapi.yml
  format: yaml
  label: Churnkey Events API
  slug: churnkey-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/churnkey/openapi/churnkey-events-api-openapi.yml
- filename: churnkey-sessions-api-openapi.yml
  format: yaml
  label: Churnkey Sessions API
  slug: churnkey-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/churnkey/openapi/churnkey-sessions-api-openapi.yml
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
  domain: churnkey.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 12:23:01 2027 GMT
  host: churnkey.co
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
- cert_expires: Mar  2 02:22:31 2027 GMT
  host: docs.churnkey.co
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
- cert_expires: Feb 10 20:22:04 2027 GMT
  host: api.churnkey.co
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
name: Churnkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Churnkey, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Churnkey
provider_slug: churnkey
slug: churnkey-domain-security
source_filename: churnkey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: churnkey.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:23:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.churnkey.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.churnkey.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:22:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: churnkey.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - ahrefs\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/churnkey/security/churnkey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Churn Prevention
- Retention
- Cancellation Flows
- Failed Payment Recovery
- Dunning
- Reactivation
- Subscription
- Software-as-a-Service
---
