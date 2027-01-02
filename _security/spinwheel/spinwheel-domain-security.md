---
api_specs:
- filename: spinwheel-bank-accounts-api-openapi.yml
  format: yaml
  label: Spinwheel Bank Accounts API
  slug: spinwheel-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-bank-accounts-api-openapi.yml
- filename: spinwheel-credit-data-api-openapi.yml
  format: yaml
  label: Spinwheel Credit Data API
  slug: spinwheel-credit-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-credit-data-api-openapi.yml
- filename: spinwheel-liabilities-api-openapi.yml
  format: yaml
  label: Spinwheel Liabilities API
  slug: spinwheel-liabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-liabilities-api-openapi.yml
- filename: spinwheel-payments-api-openapi.yml
  format: yaml
  label: Spinwheel Payments API
  slug: spinwheel-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-payments-api-openapi.yml
- filename: spinwheel-reference-api-openapi.yml
  format: yaml
  label: Spinwheel Reference API
  slug: spinwheel-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-reference-api-openapi.yml
- filename: spinwheel-users-api-openapi.yml
  format: yaml
  label: Spinwheel Users API
  slug: spinwheel-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-users-api-openapi.yml
- filename: spinwheel-webhooks-api-openapi.yml
  format: yaml
  label: Spinwheel Webhooks API
  slug: spinwheel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinwheel/openapi/spinwheel-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spinwheel.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 15 20:08:40 2027 GMT
  host: www.spinwheel.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 10:18:52 2027 GMT
  host: docs.spinwheel.io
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
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.spinwheel.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spinwheel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spinwheel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spinwheel
provider_slug: spinwheel
slug: spinwheel-domain-security
source_filename: spinwheel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spinwheel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 20:08:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.spinwheel.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:18:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spinwheel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: spinwheel.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spinwheel/security/spinwheel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Credit Data
- Debt
- Liabilities
- Payments
- Embedded Finance
---
