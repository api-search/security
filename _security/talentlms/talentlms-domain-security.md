---
api_specs:
- filename: 2sAY548Kou
  format: yaml
  label: TalentLMS API
  slug: talentlms-api
  spec_type: Postman
  url: https://documenter.getpostman.com/view/31867199/2sAY548Kou
- filename: talentlms-batch-actions-api-openapi.yml
  format: yaml
  label: TalentLMS Batch Actions API
  slug: talentlms-batch-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-batch-actions-api-openapi.yml
- filename: talentlms-branch-api-openapi.yml
  format: yaml
  label: TalentLMS Branch API
  slug: talentlms-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-branch-api-openapi.yml
- filename: talentlms-category-api-openapi.yml
  format: yaml
  label: TalentLMS Category API
  slug: talentlms-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-category-api-openapi.yml
- filename: talentlms-course-api-openapi.yml
  format: yaml
  label: TalentLMS Course API
  slug: talentlms-course-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-course-api-openapi.yml
- filename: talentlms-group-api-openapi.yml
  format: yaml
  label: TalentLMS Group API
  slug: talentlms-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-group-api-openapi.yml
- filename: talentlms-learning-paths-api-openapi.yml
  format: yaml
  label: TalentLMS Learning Paths API
  slug: talentlms-learning-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-learning-paths-api-openapi.yml
- filename: talentlms-portal-api-openapi.yml
  format: yaml
  label: TalentLMS Portal API
  slug: talentlms-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-portal-api-openapi.yml
- filename: talentlms-task-api-openapi.yml
  format: yaml
  label: TalentLMS Task API
  slug: talentlms-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-task-api-openapi.yml
- filename: talentlms-timeline-api-openapi.yml
  format: yaml
  label: TalentLMS Timeline API
  slug: talentlms-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-timeline-api-openapi.yml
- filename: talentlms-unit-api-openapi.yml
  format: yaml
  label: TalentLMS Unit API
  slug: talentlms-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-unit-api-openapi.yml
- filename: talentlms-user-api-openapi.yml
  format: yaml
  label: TalentLMS User API
  slug: talentlms-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talentlms/openapi/talentlms-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "entrust.net"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: talentlms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: talentlms.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: www.talentlms.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 01:56:38 2027 GMT
  host: developers.talentlms.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: your-domain.talentlms.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TalentLMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TalentLMS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TalentLMS
provider_slug: talentlms
slug: talentlms-domain-security
source_filename: talentlms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.talentlms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.talentlms.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:56:38 2027 GMT\n  hsts: false\n- host: your-domain.talentlms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: talentlms.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"entrust.net\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: talentlms.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/talentlms/security/talentlms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LMS
- E-Learning
- Training
- Courses
- User
- Enrollment
- Education
- Human Resources
- Cloud
---
