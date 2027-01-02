---
api_specs:
- filename: national-institutes-of-health-projects-api-openapi.yml
  format: yaml
  label: National Institutes of Health Projects API
  slug: national-institutes-of-health-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-institutes-of-health/openapi/national-institutes-of-health-projects-api-openapi.yml
- filename: national-institutes-of-health-publications-api-openapi.yml
  format: yaml
  label: National Institutes of Health Publications API
  slug: national-institutes-of-health-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-institutes-of-health/openapi/national-institutes-of-health-publications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nih.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - miro
  - openai
  - webex
hosts:
- cert_expires: Feb 15 15:47:15 2027 GMT
  host: www.nih.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 22:01:08 2027 GMT
  host: api.reporter.nih.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: National Institutes of Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Institutes of Health, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Institutes of Health
provider_slug: national-institutes-of-health
slug: national-institutes-of-health-domain-security
source_filename: national-institutes-of-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 15:47:15 2027 GMT\n  hsts: null\n- host: api.reporter.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 22:01:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-institutes-of-health/security/national-institutes-of-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Health
- Research
- Funding
- Publications
---
