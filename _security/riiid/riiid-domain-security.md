---
api_specs:
- filename: riiid-openapi.yml
  format: yaml
  label: Riiid Adaptive Learning
  slug: adaptive-learning
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riiid/openapi/_original/riiid-openapi.yml
- filename: riiid-openapi.yml
  format: yaml
  label: Riiid Knowledge Tracing
  slug: knowledge-tracing
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riiid/openapi/_original/riiid-openapi.yml
- filename: riiid-openapi.yml
  format: yaml
  label: Riiid Santa
  slug: santa
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riiid/openapi/_original/riiid-openapi.yml
- filename: riiid-openapi.yml
  format: yaml
  label: Riiid Partner Solutions
  slug: partner-solutions
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riiid/openapi/_original/riiid-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: riiid.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: socra.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: www.riiid.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:24:13 2027 GMT
  host: corp.socra.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 19:40:50 2027 GMT
  host: apps.apple.com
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
name: Riiid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Riiid, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Riiid
provider_slug: riiid
slug: riiid-domain-security
source_filename: riiid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.riiid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: corp.socra.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:24:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apps.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:40:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: riiid.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: socra.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/riiid/security/riiid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Education
- Adaptive Learning
- Knowledge Tracing
- EdTech
---
