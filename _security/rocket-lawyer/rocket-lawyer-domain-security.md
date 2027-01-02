---
api_specs:
- filename: rocket-lawyer-binders-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Binders API
  slug: rocket-lawyer-binders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-binders-api-openapi.yml
- filename: rocket-lawyer-documents-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Documents API
  slug: rocket-lawyer-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-documents-api-openapi.yml
- filename: rocket-lawyer-event-consumption-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Event Consumption API
  slug: rocket-lawyer-event-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-event-consumption-api-openapi.yml
- filename: rocket-lawyer-interviews-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Interviews API
  slug: rocket-lawyer-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-interviews-api-openapi.yml
- filename: rocket-lawyer-servicetoken-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Servicetoken API
  slug: rocket-lawyer-servicetoken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-servicetoken-api-openapi.yml
- filename: rocket-lawyer-subscription-management-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Subscription Management API
  slug: rocket-lawyer-subscription-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-subscription-management-api-openapi.yml
- filename: rocket-lawyer-templates-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Templates API
  slug: rocket-lawyer-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-templates-api-openapi.yml
- filename: rocket-lawyer-access-token-api-openapi.yml
  format: yaml
  label: Rocket Lawyer Access Token API
  slug: rocket-lawyer-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-lawyer/openapi/rocket-lawyer-access-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rocketlawyer.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: Apr  4 22:07:28 2027 GMT
  host: www.rocketlawyer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 20:47:11 2027 GMT
  host: developer.rocketlawyer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 17:23:01 2027 GMT
  host: api.rocketlawyer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rocket Lawyer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rocket Lawyer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rocket Lawyer
provider_slug: rocket-lawyer
slug: rocket-lawyer-domain-security
source_filename: rocket-lawyer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rocketlawyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 22:07:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.rocketlawyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:47:11 2027 GMT\n  hsts: null\n- host: api.rocketlawyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 17:23:01 2027 GMT\n  hsts: null\ndomains:\n- domain: rocketlawyer.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocket-lawyer/security/rocket-lawyer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal
- Legal Tech
- Legal Documents
- E-Signature
- Document Creation
- Document Management
- Business Formation
- LLC Formation
- Registered Agent
- Trademarks
- Wills
- Estate Planning
- Attorney Network
- Small Business
- Membership
- Embedded UX
- Partner API
- Apigee
- OpenAPI
---
