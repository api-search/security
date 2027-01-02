---
api_specs:
- filename: api.domestika.org
  format: yaml
  label: Domestika API
  slug: domestika-api
  spec_type: OpenAPI
  url: https://api.domestika.org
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
  domain: domestika.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - stripe
hosts:
- cert_expires: May 27 00:46:55 2027 GMT
  host: www.domestika.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 00:46:55 2027 GMT
  host: api.domestika.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Domestika Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Domestika, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Domestika
provider_slug: domestika
slug: domestika-domain-security
source_filename: domestika-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.domestika.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 00:46:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.domestika.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 00:46:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: domestika.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/domestika/security/domestika-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Creative Education
- E-Learning
- Courses
- Design
- Photography
- Illustration
- Enterprise Learning
- REST API
---
