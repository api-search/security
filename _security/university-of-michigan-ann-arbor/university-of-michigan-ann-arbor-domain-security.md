---
api_specs:
- filename: university-of-michigan-ann-arbor-repository-api-openapi.yml
  format: yaml
  label: University of Michigan-Ann Arbor Repository API
  slug: university-of-michigan-ann-arbor-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-michigan-ann-arbor/openapi/university-of-michigan-ann-arbor-repository-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: umich.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 13 07:36:27 2027 GMT
  host: umich.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 14:54:36 2027 GMT
  host: www.lib.umich.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:01:24 2027 GMT
  host: its.umich.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Michigan-Ann Arbor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Michigan-Ann Arbor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: University of Michigan-Ann Arbor
provider_slug: university-of-michigan-ann-arbor
slug: university-of-michigan-ann-arbor-domain-security
source_filename: university-of-michigan-ann-arbor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: umich.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:36:27 2027 GMT\n  hsts: null\n- host: www.lib.umich.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:54:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: its.umich.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:01:24 2027 GMT\n  hsts: null\ndomains:\n- domain: umich.edu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-michigan-ann-arbor/security/university-of-michigan-ann-arbor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Michigan
- Big Ten
- Association of American Universities
- Research Data
- Institutional Repository
- Identity Federation
- OAI-PMH
- Library
- Research Computing
---
