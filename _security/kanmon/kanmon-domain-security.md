---
api_specs:
- filename: kanmon-bank-accounts-api-openapi.yml
  format: yaml
  label: Kanmon Bank Accounts API
  slug: kanmon-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-bank-accounts-api-openapi.yml
- filename: kanmon-businesses-api-openapi.yml
  format: yaml
  label: Kanmon Businesses API
  slug: kanmon-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-businesses-api-openapi.yml
- filename: kanmon-connect-tokens-api-openapi.yml
  format: yaml
  label: Kanmon Connect Tokens API
  slug: kanmon-connect-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-connect-tokens-api-openapi.yml
- filename: kanmon-documents-api-openapi.yml
  format: yaml
  label: Kanmon Documents API
  slug: kanmon-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-documents-api-openapi.yml
- filename: kanmon-draw-requests-api-openapi.yml
  format: yaml
  label: Kanmon Draw Requests API
  slug: kanmon-draw-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-draw-requests-api-openapi.yml
- filename: kanmon-embedded-sessions-api-openapi.yml
  format: yaml
  label: Kanmon Embedded Sessions API
  slug: kanmon-embedded-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-embedded-sessions-api-openapi.yml
- filename: kanmon-integrated-mca-api-openapi.yml
  format: yaml
  label: Kanmon Integrated MCA API
  slug: kanmon-integrated-mca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-integrated-mca-api-openapi.yml
- filename: kanmon-invoices-api-openapi.yml
  format: yaml
  label: Kanmon Invoices API
  slug: kanmon-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-invoices-api-openapi.yml
- filename: kanmon-issued-products-api-openapi.yml
  format: yaml
  label: Kanmon Issued Products API
  slug: kanmon-issued-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-issued-products-api-openapi.yml
- filename: kanmon-offers-api-openapi.yml
  format: yaml
  label: Kanmon Offers API
  slug: kanmon-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-offers-api-openapi.yml
- filename: kanmon-payments-api-openapi.yml
  format: yaml
  label: Kanmon Payments API
  slug: kanmon-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-payments-api-openapi.yml
- filename: kanmon-prequalifications-api-openapi.yml
  format: yaml
  label: Kanmon Prequalifications API
  slug: kanmon-prequalifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-prequalifications-api-openapi.yml
- filename: kanmon-sandbox-utilities-api-openapi.yml
  format: yaml
  label: Kanmon Sandbox Utilities API
  slug: kanmon-sandbox-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-sandbox-utilities-api-openapi.yml
- filename: kanmon-users-api-openapi.yml
  format: yaml
  label: Kanmon Users API
  slug: kanmon-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanmon/openapi/kanmon-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kanmon.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kanmon.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 17:15:13 2027 GMT
  host: www.kanmon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 20:04:49 2027 GMT
  host: kanmon.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 13:33:42 2027 GMT
  host: api.kanmon.com
  hsts: null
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
name: Kanmon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kanmon, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kanmon
provider_slug: kanmon
slug: kanmon-domain-security
source_filename: kanmon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kanmon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:15:13 2027 GMT\n  hsts: false\n- host: kanmon.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:04:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kanmon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:33:42 2027 GMT\n  hsts: null\ndomains:\n- domain: kanmon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kanmon.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kanmon/security/kanmon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Embedded Finance
- Embedded Lending
- Lending
- Working Capital
- Invoice Financing
---
