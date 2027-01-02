---
api_specs:
- filename: doorloop-accounts-api-openapi.yml
  format: yaml
  label: DoorLoop Accounts API
  slug: doorloop-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-accounts-api-openapi.yml
- filename: doorloop-communications-api-openapi.yml
  format: yaml
  label: DoorLoop Communications API
  slug: doorloop-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-communications-api-openapi.yml
- filename: doorloop-expenses-api-openapi.yml
  format: yaml
  label: DoorLoop Expenses API
  slug: doorloop-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-expenses-api-openapi.yml
- filename: doorloop-files-api-openapi.yml
  format: yaml
  label: DoorLoop Files API
  slug: doorloop-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-files-api-openapi.yml
- filename: doorloop-lease-charges-api-openapi.yml
  format: yaml
  label: DoorLoop Lease Charges API
  slug: doorloop-lease-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-lease-charges-api-openapi.yml
- filename: doorloop-lease-credits-api-openapi.yml
  format: yaml
  label: DoorLoop Lease Credits API
  slug: doorloop-lease-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-lease-credits-api-openapi.yml
- filename: doorloop-lease-payments-api-openapi.yml
  format: yaml
  label: DoorLoop Lease Payments API
  slug: doorloop-lease-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-lease-payments-api-openapi.yml
- filename: doorloop-lease-returned-payments-api-openapi.yml
  format: yaml
  label: DoorLoop Lease Returned Payments API
  slug: doorloop-lease-returned-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-lease-returned-payments-api-openapi.yml
- filename: doorloop-leases-api-openapi.yml
  format: yaml
  label: DoorLoop Leases API
  slug: doorloop-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-leases-api-openapi.yml
- filename: doorloop-notes-api-openapi.yml
  format: yaml
  label: DoorLoop Notes API
  slug: doorloop-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-notes-api-openapi.yml
- filename: doorloop-owners-api-openapi.yml
  format: yaml
  label: DoorLoop Owners API
  slug: doorloop-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-owners-api-openapi.yml
- filename: doorloop-portfolios-api-openapi.yml
  format: yaml
  label: DoorLoop Portfolios API
  slug: doorloop-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-portfolios-api-openapi.yml
- filename: doorloop-properties-api-openapi.yml
  format: yaml
  label: DoorLoop Properties API
  slug: doorloop-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-properties-api-openapi.yml
- filename: doorloop-reports-api-openapi.yml
  format: yaml
  label: DoorLoop Reports API
  slug: doorloop-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-reports-api-openapi.yml
- filename: doorloop-tasks-api-openapi.yml
  format: yaml
  label: DoorLoop Tasks API
  slug: doorloop-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-tasks-api-openapi.yml
- filename: doorloop-tenants-api-openapi.yml
  format: yaml
  label: DoorLoop Tenants API
  slug: doorloop-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-tenants-api-openapi.yml
- filename: doorloop-units-api-openapi.yml
  format: yaml
  label: DoorLoop Units API
  slug: doorloop-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-units-api-openapi.yml
- filename: doorloop-users-api-openapi.yml
  format: yaml
  label: DoorLoop Users API
  slug: doorloop-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-users-api-openapi.yml
- filename: doorloop-vendor-bills-api-openapi.yml
  format: yaml
  label: DoorLoop Vendor Bills API
  slug: doorloop-vendor-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-vendor-bills-api-openapi.yml
- filename: doorloop-vendor-credits-api-openapi.yml
  format: yaml
  label: DoorLoop Vendor Credits API
  slug: doorloop-vendor-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-vendor-credits-api-openapi.yml
- filename: doorloop-vendors-api-openapi.yml
  format: yaml
  label: DoorLoop Vendors API
  slug: doorloop-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doorloop/openapi/doorloop-vendors-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: doorloop.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Feb  9 10:32:32 2027 GMT
  host: www.doorloop.com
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
- cert_expires: Mar  3 21:39:07 2027 GMT
  host: api.doorloop.com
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
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: app.doorloop.com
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
name: DoorLoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DoorLoop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DoorLoop
provider_slug: doorloop
slug: doorloop-domain-security
source_filename: doorloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doorloop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:32:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.doorloop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.doorloop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: doorloop.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\
  \n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doorloop/security/doorloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Property Management
- Real Estate
- Leases
- Rent Collection
- Maintenance
- Accounting
- Tenant Communication
---
