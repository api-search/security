---
api_specs:
- filename: university-of-warwick-administration-api-openapi.yml
  format: yaml
  label: University of Warwick Administration API
  slug: university-of-warwick-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-warwick/openapi/university-of-warwick-administration-api-openapi.yml
- filename: university-of-warwick-jobs-api-openapi.yml
  format: yaml
  label: University of Warwick Jobs API
  slug: university-of-warwick-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-warwick/openapi/university-of-warwick-jobs-api-openapi.yml
- filename: university-of-warwick-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Warwick OAI PMH API
  slug: university-of-warwick-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-warwick/openapi/university-of-warwick-oai-pmh-api-openapi.yml
- filename: university-of-warwick-timetabling-api-openapi.yml
  format: yaml
  label: University of Warwick Timetabling API
  slug: university-of-warwick-timetabling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-warwick/openapi/university-of-warwick-timetabling-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:caa@warwick.ac.uk"
  - 0 issue "globalsign.com"
  - 0 issue "quovadisglobal.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: warwick.ac.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Jan 28 20:28:06 2027 GMT
  host: warwick.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 19:09:12 2027 GMT
  host: idp.warwick.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:40:17 2027 GMT
  host: moodle.warwick.ac.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Warwick Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Warwick, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Warwick
provider_slug: university-of-warwick
slug: university-of-warwick-domain-security
source_filename: university-of-warwick-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warwick.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:28:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.warwick.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:09:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: moodle.warwick.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:40:17 2027 GMT\n  hsts: null\ndomains:\n- domain: warwick.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:caa@warwick.ac.uk\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n\
  \  - atlassian\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-warwick/security/university-of-warwick-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- United Kingdom
- Russell Group
- Identity Federation
- Research Repository
- Course Catalog
- Timetabling
- Student Information System
- Open Data
---
