---
api_specs:
- filename: casap-auth-api-openapi.yml
  format: yaml
  label: Casap Auth API
  slug: casap-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-auth-api-openapi.yml
- filename: casap-disputes-api-openapi.yml
  format: yaml
  label: Casap Disputes API
  slug: casap-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-disputes-api-openapi.yml
- filename: casap-accounts-api-openapi.yml
  format: yaml
  label: Casap Accounts API
  slug: casap-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-accounts-api-openapi.yml
- filename: casap-intakes-api-openapi.yml
  format: yaml
  label: Casap Intakes API
  slug: casap-intakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-intakes-api-openapi.yml
- filename: casap-organizations-api-openapi.yml
  format: yaml
  label: Casap Organizations API
  slug: casap-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-organizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: casaphq.com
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
  - notion
  - postman
  - slack
hosts:
- cert_expires: Jan  9 05:19:01 2027 GMT
  host: www.casaphq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 07:41:55 2027 GMT
  host: docs.casaphq.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 04:35:55 2027 GMT
  host: api.casaphq.com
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
name: Casap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Casap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Casap
provider_slug: casap
slug: casap-domain-security
source_filename: casap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.casaphq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 05:19:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.casaphq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:41:55 2027 GMT\n  hsts: false\n- host: api.casaphq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 04:35:55 2027 GMT\n  hsts: null\ndomains:\n- domain: casaphq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - notion\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/casap/security/casap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Disputes
- Chargebacks
- Fraud Prevention
- Payments
- Banking
- Dispute Resolution
- AI Agents
---
