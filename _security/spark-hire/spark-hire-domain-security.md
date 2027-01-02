---
api_specs:
- filename: spark-hire-account-api-openapi.yml
  format: yaml
  label: Spark Hire Account API
  slug: spark-hire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-account-api-openapi.yml
- filename: spark-hire-interview-questions-api-openapi.yml
  format: yaml
  label: Spark Hire Interview Questions API
  slug: spark-hire-interview-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-interview-questions-api-openapi.yml
- filename: spark-hire-interviews-api-openapi.yml
  format: yaml
  label: Spark Hire Interviews API
  slug: spark-hire-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-interviews-api-openapi.yml
- filename: spark-hire-jobs-api-openapi.yml
  format: yaml
  label: Spark Hire Jobs API
  slug: spark-hire-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-jobs-api-openapi.yml
- filename: spark-hire-share-links-api-openapi.yml
  format: yaml
  label: Spark Hire Share Links API
  slug: spark-hire-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-share-links-api-openapi.yml
- filename: spark-hire-users-api-openapi.yml
  format: yaml
  label: Spark Hire Users API
  slug: spark-hire-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-users-api-openapi.yml
- filename: spark-hire-webhooks-api-openapi.yml
  format: yaml
  label: Spark Hire Webhooks API
  slug: spark-hire-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spark-hire/openapi/spark-hire-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sparkhire.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - microsoft
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 13 21:52:22 2027 GMT
  host: www.sparkhire.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 10:57:55 2027 GMT
  host: docs.sparkhire.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 10:57:55 2027 GMT
  host: api.sparkhire.com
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
name: Spark Hire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spark Hire, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spark Hire
provider_slug: spark-hire
slug: spark-hire-domain-security
source_filename: spark-hire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sparkhire.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:52:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sparkhire.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 10:57:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sparkhire.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 10:57:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sparkhire.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spark-hire/security/spark-hire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Video Interviewing
- Recruiting
- Hiring
- Human Resources
- Talent Assessment
- Applicant Tracking
---
