---
api_specs:
- filename: the-predictive-index-behavioral-assessments-api-openapi.yml
  format: yaml
  label: The Predictive Index Behavioral Assessments API
  slug: the-predictive-index-behavioral-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-predictive-index/openapi/the-predictive-index-behavioral-assessments-api-openapi.yml
- filename: the-predictive-index-candidates-api-openapi.yml
  format: yaml
  label: The Predictive Index Candidates API
  slug: the-predictive-index-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-predictive-index/openapi/the-predictive-index-candidates-api-openapi.yml
- filename: the-predictive-index-employees-api-openapi.yml
  format: yaml
  label: The Predictive Index Employees API
  slug: the-predictive-index-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-predictive-index/openapi/the-predictive-index-employees-api-openapi.yml
- filename: the-predictive-index-jobs-api-openapi.yml
  format: yaml
  label: The Predictive Index Jobs API
  slug: the-predictive-index-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-predictive-index/openapi/the-predictive-index-jobs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: predictiveindex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 16:11:56 2027 GMT
  host: www.predictiveindex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: developers.predictiveindex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: integrations.predictiveindex.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Predictive Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Predictive Index, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Predictive Index
provider_slug: the-predictive-index
slug: the-predictive-index-domain-security
source_filename: the-predictive-index-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.predictiveindex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:11:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.predictiveindex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: integrations.predictiveindex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: predictiveindex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-predictive-index/security/the-predictive-index-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Talent Optimization
- Human Resources
- Assessment
- Behavioral Science
- Hiring
- Recruiting
- Employee Engagement
---
