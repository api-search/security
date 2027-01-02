---
api_specs:
- filename: willo-child-organisations-api-openapi.yml
  format: yaml
  label: Willo Child Organisations API
  slug: willo-child-organisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-child-organisations-api-openapi.yml
- filename: willo-departments-api-openapi.yml
  format: yaml
  label: Willo Departments API
  slug: willo-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-departments-api-openapi.yml
- filename: willo-interview-templates-api-openapi.yml
  format: yaml
  label: Willo Interview Templates API
  slug: willo-interview-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-interview-templates-api-openapi.yml
- filename: willo-interviews-api-openapi.yml
  format: yaml
  label: Willo Interviews API
  slug: willo-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-interviews-api-openapi.yml
- filename: willo-message-templates-api-openapi.yml
  format: yaml
  label: Willo Message Templates API
  slug: willo-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-message-templates-api-openapi.yml
- filename: willo-participants-api-openapi.yml
  format: yaml
  label: Willo Participants API
  slug: willo-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-participants-api-openapi.yml
- filename: willo-reference-api-openapi.yml
  format: yaml
  label: Willo Reference API
  slug: willo-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-reference-api-openapi.yml
- filename: willo-users-api-openapi.yml
  format: yaml
  label: Willo Users API
  slug: willo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-users-api-openapi.yml
- filename: willo-webhooks-api-openapi.yml
  format: yaml
  label: Willo Webhooks API
  slug: willo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willo/openapi/willo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:support@corewide.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: willo.video
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - openai
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@postman.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpostman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  9 00:04:43 2027 GMT
  host: www.willo.video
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
- cert_expires: Mar 12 03:55:46 2027 GMT
  host: documenter.getpostman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 03:21:29 2027 GMT
  host: api.willotalent.com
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
name: Willo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Willo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Willo
provider_slug: willo
slug: willo-domain-security
source_filename: willo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.willo.video\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 00:04:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documenter.getpostman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:55:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.willotalent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:21:29 2027 GMT\n  hsts: null\ndomains:\n- domain: willo.video\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:support@corewide.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0\
  \ issuewild \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getpostman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@postman.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/willo/security/willo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Interviewing
- Recruiting
- Human Resources
- Applicant Tracking
- Screening
- Async Video
---
