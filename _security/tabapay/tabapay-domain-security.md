---
api_specs:
- filename: tabapay-3d-secure-api-openapi.yml
  format: yaml
  label: TabaPay 3D Secure API
  slug: tabapay-3d-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-3d-secure-api-openapi.yml
- filename: tabapay-account-api-openapi.yml
  format: yaml
  label: TabaPay Account API
  slug: tabapay-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-account-api-openapi.yml
- filename: tabapay-bank-api-openapi.yml
  format: yaml
  label: TabaPay Bank API
  slug: tabapay-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-bank-api-openapi.yml
- filename: tabapay-card-api-openapi.yml
  format: yaml
  label: TabaPay Card API
  slug: tabapay-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-card-api-openapi.yml
- filename: tabapay-client-api-openapi.yml
  format: yaml
  label: TabaPay Client API
  slug: tabapay-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-client-api-openapi.yml
- filename: tabapay-fxrate-api-openapi.yml
  format: yaml
  label: TabaPay FXRate API
  slug: tabapay-fxrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-fxrate-api-openapi.yml
- filename: tabapay-health-api-openapi.yml
  format: yaml
  label: TabaPay Health API
  slug: tabapay-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-health-api-openapi.yml
- filename: tabapay-key-api-openapi.yml
  format: yaml
  label: TabaPay Key API
  slug: tabapay-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-key-api-openapi.yml
- filename: tabapay-ledger-api-openapi.yml
  format: yaml
  label: TabaPay Ledger API
  slug: tabapay-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-ledger-api-openapi.yml
- filename: tabapay-ofac-api-openapi.yml
  format: yaml
  label: TabaPay OFAC API
  slug: tabapay-ofac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-ofac-api-openapi.yml
- filename: tabapay-subclient-api-openapi.yml
  format: yaml
  label: TabaPay SubClient API
  slug: tabapay-subclient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-subclient-api-openapi.yml
- filename: tabapay-tag-api-openapi.yml
  format: yaml
  label: TabaPay Tag API
  slug: tabapay-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-tag-api-openapi.yml
- filename: tabapay-transaction-api-openapi.yml
  format: yaml
  label: TabaPay Transaction API
  slug: tabapay-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-transaction-api-openapi.yml
- filename: tabapay-user-api-openapi.yml
  format: yaml
  label: TabaPay User API
  slug: tabapay-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-user-api-openapi.yml
- filename: tabapay-verification-api-openapi.yml
  format: yaml
  label: TabaPay Verification API
  slug: tabapay-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-verification-api-openapi.yml
- filename: tabapay-transaction-request-api-openapi.yml
  format: yaml
  label: TabaPay Transaction Request API
  slug: tabapay-transaction-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabapay/openapi/tabapay-transaction-request-api-openapi.yml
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
  domain: tabapay.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jan 23 04:08:49 2027 GMT
  host: tabapay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 12:39:43 2027 GMT
  host: developers.tabapay.com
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
- host: api.tabapay.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TabaPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TabaPay, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TabaPay
provider_slug: tabapay
slug: tabapay-domain-security
source_filename: tabapay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tabapay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:08:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.tabapay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:39:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tabapay.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tabapay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tabapay/security/tabapay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Instant Payments
- Money Movement
- Payouts
- Cards
- Real-Time Payments
- ACH
---
