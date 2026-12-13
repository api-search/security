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
- caa:
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 128 issue "amazon.com"
  - 128 issuewild "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: mycase.com
  spf: true
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:devops@stoplight.io"
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: stoplight.io
  spf: true
hosts:
- cert_expires: Jan 18 17:06:04 2027 GMT
  host: www.mycase.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: mycaseapi.stoplight.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.mycase.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MyCase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyCase, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MyCase
provider_slug: mycase
slug: mycase-domain-security
source_filename: mycase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mycase.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:06:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mycaseapi.stoplight.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mycase.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mycase.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 128 issue \"amazon.com\"\n  - 128 issuewild \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: stoplight.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:devops@stoplight.io\"\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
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
