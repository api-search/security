---
api_specs:
- filename: lawvu-fields-api-openapi.yml
  format: yaml
  label: LawVu Fields API
  slug: lawvu-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-fields-api-openapi.yml
- filename: lawvu-files-api-openapi.yml
  format: yaml
  label: LawVu Files API
  slug: lawvu-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-files-api-openapi.yml
- filename: lawvu-invoices-api-openapi.yml
  format: yaml
  label: LawVu Invoices API
  slug: lawvu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-invoices-api-openapi.yml
- filename: lawvu-matters-api-openapi.yml
  format: yaml
  label: LawVu Matters API
  slug: lawvu-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-matters-api-openapi.yml
- filename: lawvu-teams-api-openapi.yml
  format: yaml
  label: LawVu Teams API
  slug: lawvu-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-teams-api-openapi.yml
- filename: lawvu-users-api-openapi.yml
  format: yaml
  label: LawVu Users API
  slug: lawvu-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-users-api-openapi.yml
- filename: lawvu-contracts-api-openapi.yml
  format: yaml
  label: LawVu Contracts API
  slug: lawvu-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-contracts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:mailto:dmarc-reports+caa@lawvu.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lawvu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Jan 28 23:33:40 2027 GMT
  host: lawvu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 16:47:31 2027 GMT
  host: api-docs.lawvu.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 08:06:03 2027 GMT
  host: api.lawvu.com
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
name: LawVu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LawVu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LawVu
provider_slug: lawvu
slug: lawvu-domain-security
source_filename: lawvu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lawvu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:33:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.lawvu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:47:31 2027 GMT\n  hsts: false\n- host: api.lawvu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:06:03 2027 GMT\n  hsts: null\ndomains:\n- domain: lawvu.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:mailto:dmarc-reports+caa@lawvu.com\"\n  - 0 issue \"amazon.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lawvu/security/lawvu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Legal
- Legal Tech
- Legal Operations
- Contract Lifecycle Management
- Matter Management
- Document Management
- Spend Management
- Software-as-a-Service
- Workflows
---
