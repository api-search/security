---
api_specs:
- filename: indeed-candidates-api-openapi.yml
  format: yaml
  label: Indeed Candidates API
  slug: indeed-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indeed/openapi/indeed-candidates-api-openapi.yml
- filename: indeed-employers-api-openapi.yml
  format: yaml
  label: Indeed Employers API
  slug: indeed-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indeed/openapi/indeed-employers-api-openapi.yml
- filename: indeed-jobs-api-openapi.yml
  format: yaml
  label: Indeed Jobs API
  slug: indeed-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indeed/openapi/indeed-jobs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: indeed.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - openai
  - twilio
hosts:
- cert_expires: Feb 10 03:40:18 2027 GMT
  host: www.indeed.com
  hsts: null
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
- cert_expires: Feb 23 07:41:55 2027 GMT
  host: developer.indeed.com
  hsts: null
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
- host: api.indeed.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Indeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indeed, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Indeed
provider_slug: indeed
slug: indeed-domain-security
source_filename: indeed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indeed.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:40:18 2027 GMT\n  hsts: null\n- host: developer.indeed.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:41:55 2027 GMT\n  hsts: null\n- host: api.indeed.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: indeed.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indeed/security/indeed-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Careers
- Employment
- Hiring
- Job Search
- Job
- Recruiting
---
