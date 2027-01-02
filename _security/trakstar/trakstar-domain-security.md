---
api_specs:
- filename: trakstar-auth-api-openapi.yml
  format: yaml
  label: Trakstar Auth API
  slug: trakstar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-auth-api-openapi.yml
- filename: trakstar-candidate-messages-api-openapi.yml
  format: yaml
  label: Trakstar Candidate Messages API
  slug: trakstar-candidate-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-candidate-messages-api-openapi.yml
- filename: trakstar-candidates-api-openapi.yml
  format: yaml
  label: Trakstar Candidates API
  slug: trakstar-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-candidates-api-openapi.yml
- filename: trakstar-courses-api-openapi.yml
  format: yaml
  label: Trakstar Courses API
  slug: trakstar-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-courses-api-openapi.yml
- filename: trakstar-evaluations-api-openapi.yml
  format: yaml
  label: Trakstar Evaluations API
  slug: trakstar-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-evaluations-api-openapi.yml
- filename: trakstar-groups-api-openapi.yml
  format: yaml
  label: Trakstar Groups API
  slug: trakstar-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-groups-api-openapi.yml
- filename: trakstar-internal-notes-api-openapi.yml
  format: yaml
  label: Trakstar Internal Notes API
  slug: trakstar-internal-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-internal-notes-api-openapi.yml
- filename: trakstar-interviews-api-openapi.yml
  format: yaml
  label: Trakstar Interviews API
  slug: trakstar-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-interviews-api-openapi.yml
- filename: trakstar-openings-api-openapi.yml
  format: yaml
  label: Trakstar Openings API
  slug: trakstar-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-openings-api-openapi.yml
- filename: trakstar-reviews-api-openapi.yml
  format: yaml
  label: Trakstar Reviews API
  slug: trakstar-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-reviews-api-openapi.yml
- filename: trakstar-to-dos-api-openapi.yml
  format: yaml
  label: Trakstar To-Dos API
  slug: trakstar-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-to-dos-api-openapi.yml
- filename: trakstar-users-api-openapi.yml
  format: yaml
  label: Trakstar Users API
  slug: trakstar-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trakstar/openapi/trakstar-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trakstar.com
  mta_sts: false
  mx: 9
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: recruiterbox.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 22 16:40:43 2027 GMT
  host: www.trakstar.com
  hsts: false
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
- cert_expires: Jan 18 14:17:50 2027 GMT
  host: developers.recruiterbox.com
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
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: companyname.hire.trakstar.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trakstar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trakstar, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trakstar
provider_slug: trakstar
slug: trakstar-domain-security
source_filename: trakstar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trakstar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:40:43 2027 GMT\n  hsts: false\n- host: developers.recruiterbox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:17:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: companyname.hire.trakstar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trakstar.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\
  \n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 9\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: recruiterbox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trakstar/security/trakstar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Performance Management
- Talent Management
- Applicant Tracking
- LMS
- 360 Feedback
- Goal Management
- Employee Development
- Performance Appraisal
---
