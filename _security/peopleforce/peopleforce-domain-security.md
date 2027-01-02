---
api_specs:
- filename: peopleforce-candidates-api-openapi.yml
  format: yaml
  label: PeopleForce Candidates API
  slug: peopleforce-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-candidates-api-openapi.yml
- filename: peopleforce-departments-api-openapi.yml
  format: yaml
  label: PeopleForce Departments API
  slug: peopleforce-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-departments-api-openapi.yml
- filename: peopleforce-divisions-api-openapi.yml
  format: yaml
  label: PeopleForce Divisions API
  slug: peopleforce-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-divisions-api-openapi.yml
- filename: peopleforce-employees-api-openapi.yml
  format: yaml
  label: PeopleForce Employees API
  slug: peopleforce-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-employees-api-openapi.yml
- filename: peopleforce-leave-requests-api-openapi.yml
  format: yaml
  label: PeopleForce Leave Requests API
  slug: peopleforce-leave-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-leave-requests-api-openapi.yml
- filename: peopleforce-positions-api-openapi.yml
  format: yaml
  label: PeopleForce Positions API
  slug: peopleforce-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-positions-api-openapi.yml
- filename: peopleforce-vacancies-api-openapi.yml
  format: yaml
  label: PeopleForce Vacancies API
  slug: peopleforce-vacancies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleforce/openapi/peopleforce-vacancies-api-openapi.yml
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
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peopleforce.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Feb 15 08:13:12 2027 GMT
  host: peopleforce.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:13:12 2027 GMT
  host: developer.peopleforce.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:13:12 2027 GMT
  host: app.peopleforce.io
  hsts: true
  hsts_max_age: 15552000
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
name: PeopleForce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PeopleForce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PeopleForce
provider_slug: peopleforce
slug: peopleforce-domain-security
source_filename: peopleforce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peopleforce.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developer.peopleforce.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.peopleforce.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: peopleforce.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\
  \n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - zoom\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peopleforce/security/peopleforce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Recruiting
- Employees
---
