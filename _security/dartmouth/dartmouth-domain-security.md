---
api_specs:
- filename: dartmouth-classsearch-api-openapi.yml
  format: yaml
  label: Dartmouth College Class Search API
  slug: dartmouth-classsearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dartmouth/openapi/dartmouth-classsearch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuemail "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issuemail "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "emsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dartmouth.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb  5 21:44:38 2027 GMT
  host: home.dartmouth.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- host: developer.dartmouth.edu
  https: false
  https_record:
    present: false
- host: api.dartmouth.edu
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dartmouth College Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dartmouth College, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dartmouth College
provider_slug: dartmouth
slug: dartmouth-domain-security
source_filename: dartmouth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: home.dartmouth.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 21:44:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.dartmouth.edu\n  https_record:\n    present: false\n  https: false\n- host: api.dartmouth.edu\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dartmouth.edu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuemail \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuemail \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"emsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dartmouth/security/dartmouth-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United States
- Ivy League
- Private Research University
- Course Catalog
- Identity Federation
- Research Data
- Open Data
- Artificial Intelligence
---
