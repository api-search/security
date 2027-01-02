---
api_specs:
- filename: twenty-companies-api-openapi.yml
  format: yaml
  label: Twenty Companies API
  slug: twenty-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-companies-api-openapi.yml
- filename: twenty-fields-api-openapi.yml
  format: yaml
  label: Twenty Fields API
  slug: twenty-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-fields-api-openapi.yml
- filename: twenty-notes-api-openapi.yml
  format: yaml
  label: Twenty Notes API
  slug: twenty-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-notes-api-openapi.yml
- filename: twenty-objects-api-openapi.yml
  format: yaml
  label: Twenty Objects API
  slug: twenty-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-objects-api-openapi.yml
- filename: twenty-opportunities-api-openapi.yml
  format: yaml
  label: Twenty Opportunities API
  slug: twenty-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-opportunities-api-openapi.yml
- filename: twenty-people-api-openapi.yml
  format: yaml
  label: Twenty People API
  slug: twenty-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-people-api-openapi.yml
- filename: twenty-relations-api-openapi.yml
  format: yaml
  label: Twenty Relations API
  slug: twenty-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-relations-api-openapi.yml
- filename: twenty-tasks-api-openapi.yml
  format: yaml
  label: Twenty Tasks API
  slug: twenty-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-tasks-api-openapi.yml
- filename: twenty-open-api-api-openapi.yml
  format: yaml
  label: Twenty Open API
  slug: twenty-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twenty/openapi/twenty-open-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: twenty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  3 02:43:18 2027 GMT
  host: twenty.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 28 18:02:05 2027 GMT
  host: docs.twenty.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 10 23:35:52 2027 GMT
  host: api.twenty.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Twenty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Twenty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Twenty
provider_slug: twenty
slug: twenty-domain-security
source_filename: twenty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twenty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:43:18 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.twenty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.twenty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:35:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: twenty.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"\
  comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/twenty/security/twenty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CRM
- Open Source
- REST
- GraphQL
- Webhook
- Self-Hosted
- Companies
- People
- Opportunities
- Workflows
- AI Agents
- Custom Objects
---
