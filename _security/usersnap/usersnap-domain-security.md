---
api_specs:
- filename: usersnap-feedback-api-openapi.yml
  format: yaml
  label: Usersnap Feedback API
  slug: usersnap-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usersnap/openapi/usersnap-feedback-api-openapi.yml
- filename: usersnap-pre-submit-api-openapi.yml
  format: yaml
  label: Usersnap Pre Submit API
  slug: usersnap-pre-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usersnap/openapi/usersnap-pre-submit-api-openapi.yml
- filename: usersnap-project-api-openapi.yml
  format: yaml
  label: Usersnap Project API
  slug: usersnap-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usersnap/openapi/usersnap-project-api-openapi.yml
- filename: usersnap-submit-api-openapi.yml
  format: yaml
  label: Usersnap Submit API
  slug: usersnap-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usersnap/openapi/usersnap-submit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usersnap.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - zoom
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: usersnap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 30 09:36:37 2027 GMT
  host: help.usersnap.com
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
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: platform.usersnap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Usersnap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Usersnap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Usersnap
provider_slug: usersnap
slug: usersnap-domain-security
source_filename: usersnap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usersnap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.usersnap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:36:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.usersnap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: usersnap.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usersnap/security/usersnap-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Feedback
- Bug Tracking
- Customer Experience
- Product Management
- Surveys
- Software-as-a-Service
---
