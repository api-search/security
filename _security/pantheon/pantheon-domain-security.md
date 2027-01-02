---
api_specs:
- filename: openapi.yml
  format: yaml
  label: Pantheon REST API
  slug: pantheon-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/pantheon/refs/heads/main/openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pantheon.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - globalsign
  - google
  - miro
  - stripe
hosts:
- cert_expires: Mar  1 00:12:57 2027 GMT
  host: pantheon.io
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 21:43:37 2027 GMT
  host: docs.pantheon.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 13:48:42 2027 GMT
  host: terminus.pantheon.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pantheon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pantheon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pantheon
provider_slug: pantheon
slug: pantheon-domain-security
source_filename: pantheon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pantheon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:12:57 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.pantheon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:43:37 2027 GMT\n  hsts: false\n- host: terminus.pantheon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:48:42 2027 GMT\n  hsts: null\ndomains:\n- domain: pantheon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pantheon/security/pantheon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Ops
- WordPress
- Drupal
- CMS
- Hosting
- CDN
- DevOps
- Deployment
- Sites
- Environment
---
