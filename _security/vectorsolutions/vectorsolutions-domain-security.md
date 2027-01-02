---
api_specs:
- filename: vectorsolutions-courses-api-openapi.yml
  format: yaml
  label: Vector Solutions Courses API
  slug: vectorsolutions-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-courses-api-openapi.yml
- filename: vectorsolutions-credential-assignment-api-openapi.yml
  format: yaml
  label: Vector Solutions Credential Assignment API
  slug: vectorsolutions-credential-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-credential-assignment-api-openapi.yml
- filename: vectorsolutions-credential-categories-api-openapi.yml
  format: yaml
  label: Vector Solutions Credential Categories API
  slug: vectorsolutions-credential-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-credential-categories-api-openapi.yml
- filename: vectorsolutions-credentials-api-openapi.yml
  format: yaml
  label: Vector Solutions Credentials API
  slug: vectorsolutions-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-credentials-api-openapi.yml
- filename: vectorsolutions-feature-access-api-openapi.yml
  format: yaml
  label: Vector Solutions Feature Access API
  slug: vectorsolutions-feature-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-feature-access-api-openapi.yml
- filename: vectorsolutions-profile-categories-api-openapi.yml
  format: yaml
  label: Vector Solutions Profile Categories API
  slug: vectorsolutions-profile-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-profile-categories-api-openapi.yml
- filename: vectorsolutions-profile-group-assignment-api-openapi.yml
  format: yaml
  label: Vector Solutions Profile Group Assignment API
  slug: vectorsolutions-profile-group-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-profile-group-assignment-api-openapi.yml
- filename: vectorsolutions-profile-groups-api-openapi.yml
  format: yaml
  label: Vector Solutions Profile Groups API
  slug: vectorsolutions-profile-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-profile-groups-api-openapi.yml
- filename: vectorsolutions-sites-api-openapi.yml
  format: yaml
  label: Vector Solutions Sites API
  slug: vectorsolutions-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-sites-api-openapi.yml
- filename: vectorsolutions-supervisor-access-api-openapi.yml
  format: yaml
  label: Vector Solutions Supervisor Access API
  slug: vectorsolutions-supervisor-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-supervisor-access-api-openapi.yml
- filename: vectorsolutions-training-assignments-api-openapi.yml
  format: yaml
  label: Vector Solutions Training Assignments API
  slug: vectorsolutions-training-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-training-assignments-api-openapi.yml
- filename: vectorsolutions-user-emails-api-openapi.yml
  format: yaml
  label: Vector Solutions User Emails API
  slug: vectorsolutions-user-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-user-emails-api-openapi.yml
- filename: vectorsolutions-user-history-api-openapi.yml
  format: yaml
  label: Vector Solutions User History API
  slug: vectorsolutions-user-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-user-history-api-openapi.yml
- filename: vectorsolutions-users-api-openapi.yml
  format: yaml
  label: Vector Solutions Users API
  slug: vectorsolutions-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorsolutions/openapi/vectorsolutions-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vectorsolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: targetsolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 10:35:34 2027 GMT
  host: vectorsolutions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: developers.targetsolutions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.targetsolutions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vector Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vector Solutions, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vector Solutions
provider_slug: vectorsolutions
slug: vectorsolutions-domain-security
source_filename: vectorsolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vectorsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:35:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.targetsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.targetsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: vectorsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: targetsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectorsolutions/security/vectorsolutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Training
- LMS
- Compliance
- Public Safety
- Workforce Management
- EHS
- Education
---
