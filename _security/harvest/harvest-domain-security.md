---
api_specs:
- filename: harvest-clients-api-openapi.yml
  format: yaml
  label: Harvest Clients API
  slug: harvest-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-clients-api-openapi.yml
- filename: harvest-company-api-openapi.yml
  format: yaml
  label: Harvest Company API
  slug: harvest-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-company-api-openapi.yml
- filename: harvest-estimates-api-openapi.yml
  format: yaml
  label: Harvest Estimates API
  slug: harvest-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-estimates-api-openapi.yml
- filename: harvest-expenses-api-openapi.yml
  format: yaml
  label: Harvest Expenses API
  slug: harvest-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-expenses-api-openapi.yml
- filename: harvest-invoices-api-openapi.yml
  format: yaml
  label: Harvest Invoices API
  slug: harvest-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-invoices-api-openapi.yml
- filename: harvest-projects-api-openapi.yml
  format: yaml
  label: Harvest Projects API
  slug: harvest-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-projects-api-openapi.yml
- filename: harvest-reports-api-openapi.yml
  format: yaml
  label: Harvest Reports API
  slug: harvest-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-reports-api-openapi.yml
- filename: harvest-roles-api-openapi.yml
  format: yaml
  label: Harvest Roles API
  slug: harvest-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-roles-api-openapi.yml
- filename: harvest-tasks-api-openapi.yml
  format: yaml
  label: Harvest Tasks API
  slug: harvest-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-tasks-api-openapi.yml
- filename: harvest-users-api-openapi.yml
  format: yaml
  label: Harvest Users API
  slug: harvest-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-users-api-openapi.yml
- filename: harvest-time-entries-api-openapi.yml
  format: yaml
  label: Harvest Time Entries API
  slug: harvest-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harvest/openapi/harvest-time-entries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getharvest.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:systems@getharvest.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: harvestapp.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 00:14:51 2027 GMT
  host: www.getharvest.com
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
- cert_expires: Jan 24 17:41:28 2027 GMT
  host: help.getharvest.com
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
- cert_expires: Feb 23 05:00:34 2027 GMT
  host: api.harvestapp.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Harvest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harvest, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Harvest
provider_slug: harvest
slug: harvest-domain-security
source_filename: harvest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getharvest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:14:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.getharvest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:41:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.harvestapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:00:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getharvest.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\
  \n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: harvestapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:systems@getharvest.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/harvest/security/harvest-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Time Tracking
- Project Management
- Invoicing
- Expense Tracking
- Timesheets
- Professional Services
- Harvest
---
