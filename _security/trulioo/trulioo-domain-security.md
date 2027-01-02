---
api_specs:
- filename: trulioo-verifications-api-openapi.yml
  format: yaml
  label: Trulioo Verifications API
  slug: trulioo-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-verifications-api-openapi.yml
- filename: trulioo-configuration-api-openapi.yml
  format: yaml
  label: Trulioo Configuration API
  slug: trulioo-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-configuration-api-openapi.yml
- filename: trulioo-connection-api-openapi.yml
  format: yaml
  label: Trulioo Connection API
  slug: trulioo-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-connection-api-openapi.yml
- filename: trulioo-business-verification-api-openapi.yml
  format: yaml
  label: Trulioo Business Verification API
  slug: trulioo-business-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-business-verification-api-openapi.yml
- filename: trulioo-person-fraud-api-openapi.yml
  format: yaml
  label: Trulioo Person Fraud API
  slug: trulioo-person-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-person-fraud-api-openapi.yml
- filename: trulioo-document-verification-api-openapi.yml
  format: yaml
  label: Trulioo Identity Document Verification API
  slug: trulioo-document-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-document-verification-api-openapi.yml
- filename: trulioo-authentication-api-openapi.yml
  format: yaml
  label: Trulioo Authentication API
  slug: trulioo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-authentication-api-openapi.yml
- filename: trulioo-business-configuration-api-openapi.yml
  format: yaml
  label: Trulioo Business Configuration API
  slug: trulioo-business-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-business-configuration-api-openapi.yml
- filename: trulioo-business-reports-api-openapi.yml
  format: yaml
  label: Trulioo Business Reports API
  slug: trulioo-business-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-business-reports-api-openapi.yml
- filename: trulioo-business-search-api-openapi.yml
  format: yaml
  label: Trulioo Business Search API
  slug: trulioo-business-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-business-search-api-openapi.yml
- filename: trulioo-document-configuration-api-openapi.yml
  format: yaml
  label: Trulioo Document Configuration API
  slug: trulioo-document-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-document-configuration-api-openapi.yml
- filename: trulioo-documents-api-openapi.yml
  format: yaml
  label: Trulioo Documents API
  slug: trulioo-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-documents-api-openapi.yml
- filename: trulioo-end-clients-api-openapi.yml
  format: yaml
  label: Trulioo End Clients API
  slug: trulioo-end-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-end-clients-api-openapi.yml
- filename: trulioo-events-api-openapi.yml
  format: yaml
  label: Trulioo Events API
  slug: trulioo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-events-api-openapi.yml
- filename: trulioo-flows-api-openapi.yml
  format: yaml
  label: Trulioo Flows API
  slug: trulioo-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-flows-api-openapi.yml
- filename: trulioo-known-faces-api-openapi.yml
  format: yaml
  label: Trulioo Known Faces API
  slug: trulioo-known-faces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-known-faces-api-openapi.yml
- filename: trulioo-sessions-api-openapi.yml
  format: yaml
  label: Trulioo Sessions API
  slug: trulioo-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-sessions-api-openapi.yml
- filename: trulioo-transactions-api-openapi.yml
  format: yaml
  label: Trulioo Transactions API
  slug: trulioo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-transactions-api-openapi.yml
- filename: trulioo-workflows-api-openapi.yml
  format: yaml
  label: Trulioo Workflows API
  slug: trulioo-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trulioo/openapi/trulioo-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trulioo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 14 15:49:02 2027 GMT
  host: www.trulioo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 22:46:27 2027 GMT
  host: developer.trulioo.com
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
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: api.trulioo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trulioo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trulioo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trulioo
provider_slug: trulioo
slug: trulioo-domain-security
source_filename: trulioo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trulioo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:49:02 2027 GMT\n  hsts: false\n- host: developer.trulioo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:46:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.trulioo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trulioo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trulioo/security/trulioo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity Verification
- KYC
- KYB
- AML
- Watchlist Screening
- Biometrics
- Document Verification
- Fraud Prevention
- Compliance
- Global Identity
---
