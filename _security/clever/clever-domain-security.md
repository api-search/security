---
api_specs:
- filename: clever-events-api-openapi.yml
  format: yaml
  label: Clever Events API
  slug: clever-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-events-api-openapi.yml
- filename: clever-assignments-api-openapi.yml
  format: yaml
  label: Clever Assignments API
  slug: clever-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-assignments-api-openapi.yml
- filename: clever-districts-api-openapi.yml
  format: yaml
  label: Clever Districts API
  slug: clever-districts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-districts-api-openapi.yml
- filename: clever-schools-api-openapi.yml
  format: yaml
  label: Clever Schools API
  slug: clever-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-schools-api-openapi.yml
- filename: clever-sections-api-openapi.yml
  format: yaml
  label: Clever Sections API
  slug: clever-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-sections-api-openapi.yml
- filename: clever-submissions-api-openapi.yml
  format: yaml
  label: Clever Submissions API
  slug: clever-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-submissions-api-openapi.yml
- filename: clever-contacts-api-openapi.yml
  format: yaml
  label: Clever Contacts API
  slug: clever-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-contacts-api-openapi.yml
- filename: clever-district-admins-api-openapi.yml
  format: yaml
  label: Clever District Admins API
  slug: clever-district-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-district-admins-api-openapi.yml
- filename: clever-school-admins-api-openapi.yml
  format: yaml
  label: Clever School Admins API
  slug: clever-school-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-school-admins-api-openapi.yml
- filename: clever-students-api-openapi.yml
  format: yaml
  label: Clever Students API
  slug: clever-students-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-students-api-openapi.yml
- filename: clever-teachers-api-openapi.yml
  format: yaml
  label: Clever Teachers API
  slug: clever-teachers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-teachers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clever.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: clever.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 12:17:01 2027 GMT
  host: dev.clever.com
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
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.clever.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clever Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clever, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clever
provider_slug: clever
slug: clever-domain-security
source_filename: clever-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clever.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.clever.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:17:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.clever.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: clever.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clever/security/clever-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- K-12
- EdTech
- SSO
- Rostering
- Identity
- Student Data
- LMS
- SIS
- Identity Federation
---
