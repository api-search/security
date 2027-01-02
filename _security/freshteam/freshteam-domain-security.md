---
api_specs:
- filename: freshteam-applicants-api-openapi.yml
  format: yaml
  label: Freshteam Applicants API
  slug: freshteam-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshteam/openapi/freshteam-applicants-api-openapi.yml
- filename: freshteam-employees-api-openapi.yml
  format: yaml
  label: Freshteam Employees API
  slug: freshteam-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshteam/openapi/freshteam-employees-api-openapi.yml
- filename: freshteam-job-postings-api-openapi.yml
  format: yaml
  label: Freshteam Job Postings API
  slug: freshteam-job-postings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshteam/openapi/freshteam-job-postings-api-openapi.yml
- filename: freshteam-onboarding-api-openapi.yml
  format: yaml
  label: Freshteam Onboarding API
  slug: freshteam-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshteam/openapi/freshteam-onboarding-api-openapi.yml
- filename: freshteam-time-off-api-openapi.yml
  format: yaml
  label: Freshteam Time-off API
  slug: freshteam-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshteam/openapi/freshteam-time-off-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freshworks.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freshteam.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 16 08:48:43 2027 GMT
  host: www.freshworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: developers.freshteam.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Freshteam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freshteam, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Freshteam
provider_slug: freshteam
slug: freshteam-domain-security
source_filename: freshteam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freshworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:48:43 2027 GMT\n  hsts: null\n- host: developers.freshteam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: freshworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: freshteam.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freshteam/security/freshteam-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Human Resources
- HRIS
- Applicant Tracking
- Recruiting
- Employee Management
- Onboarding
- Time Off
- HR Software
- End of Life
---
