---
api_specs:
- filename: gett-authentication-api-openapi.yml
  format: yaml
  label: Gett Authentication API
  slug: gett-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gett/openapi/gett-authentication-api-openapi.yml
- filename: gett-employee-management-api-openapi.yml
  format: yaml
  label: Gett Employee Management API
  slug: gett-employee-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gett/openapi/gett-employee-management-api-openapi.yml
- filename: gett-finance-api-openapi.yml
  format: yaml
  label: Gett Finance API
  slug: gett-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gett/openapi/gett-finance-api-openapi.yml
- filename: gett-orders-api-openapi.yml
  format: yaml
  label: Gett Orders API
  slug: gett-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gett/openapi/gett-orders-api-openapi.yml
- filename: gett-products-api-openapi.yml
  format: yaml
  label: Gett Products API
  slug: gett-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gett/openapi/gett-products-api-openapi.yml
- filename: gett-webhooks-api-openapi.yml
  format: yaml
  label: Gett Webhooks API
  slug: gett-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gett/openapi/gett-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gett.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: gett.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:36:31 2027 GMT
  host: developer.gett.com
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
- cert_expires: Mar  3 20:55:13 2027 GMT
  host: business-api.gett.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gett Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gett, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gett
provider_slug: gett
slug: gett-domain-security
source_filename: gett-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gett.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.gett.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:36:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: business-api.gett.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:55:13 2027 GMT\n  hsts: null\ndomains:\n- domain: gett.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild\
  \ \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gett/security/gett-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ground Transportation
- Corporate Travel
- Ride Booking
- Business Travel
- Expense Management
---
