---
api_specs:
- filename: mycase-case-stages-api-openapi.yml
  format: yaml
  label: MyCase Case Stages API
  slug: mycase-case-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-case-stages-api-openapi.yml
- filename: mycase-cases-api-openapi.yml
  format: yaml
  label: MyCase Cases API
  slug: mycase-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-cases-api-openapi.yml
- filename: mycase-companies-api-openapi.yml
  format: yaml
  label: MyCase Companies API
  slug: mycase-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-companies-api-openapi.yml
- filename: mycase-contacts-api-openapi.yml
  format: yaml
  label: MyCase Contacts API
  slug: mycase-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-contacts-api-openapi.yml
- filename: mycase-documents-api-openapi.yml
  format: yaml
  label: MyCase Documents API
  slug: mycase-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-documents-api-openapi.yml
- filename: mycase-events-api-openapi.yml
  format: yaml
  label: MyCase Events API
  slug: mycase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-events-api-openapi.yml
- filename: mycase-firm-api-openapi.yml
  format: yaml
  label: MyCase Firm API
  slug: mycase-firm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-firm-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mycase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - slack
  - twilio
  - zoom
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:devops@stoplight.io"
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 18 17:06:04 2027 GMT
  host: www.mycase.com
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
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: mycaseapi.stoplight.io
  hsts: null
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
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.mycase.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MyCase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyCase, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MyCase
provider_slug: mycase
slug: mycase-domain-security
source_filename: mycase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mycase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:06:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mycaseapi.stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\n- host: api.mycase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mycase.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n\
  \  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - slack\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stoplight.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:devops@stoplight.io\"\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mycase/security/mycase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Calendaring
- Case Management
- Client Portal
- Document Management
- Invoicing
- Law Firms
- Legal
- Legal Practice Management
- Legal Tech
- Matter Management
- OAuth
- Payments
- Practice Management
- Time Tracking
- Webhook
- Authentication
---
