---
api_specs:
- filename: indiegogo-creators-api-openapi.yml
  format: yaml
  label: Indiegogo Creators API
  slug: indiegogo-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indiegogo/openapi/indiegogo-creators-api-openapi.yml
- filename: indiegogo-projects-api-openapi.yml
  format: yaml
  label: Indiegogo Projects API
  slug: indiegogo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indiegogo/openapi/indiegogo-projects-api-openapi.yml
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
  domain: indiegogo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - slack
hosts:
- cert_expires: Mar  4 05:04:27 2027 GMT
  host: www.indiegogo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 15:07:41 2027 GMT
  host: help.indiegogo.com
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
name: Indiegogo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indiegogo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Indiegogo
provider_slug: indiegogo
slug: indiegogo-domain-security
source_filename: indiegogo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indiegogo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:04:27 2027 GMT\n  hsts: null\n- host: help.indiegogo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:07:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: indiegogo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indiegogo/security/indiegogo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Crowdfunding
- Fundraising
- Campaigns
- Payments
- Marketplace
- Creators
---
