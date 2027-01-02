---
api_specs:
- filename: lexgo-be-events-api-openapi.yml
  format: yaml
  label: lexgo-be Events API
  slug: lexgo-be-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-events-api-openapi.yml
- filename: lexgo-be-functions-api-openapi.yml
  format: yaml
  label: lexgo-be Functions API
  slug: lexgo-be-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-functions-api-openapi.yml
- filename: lexgo-be-jobs-api-openapi.yml
  format: yaml
  label: lexgo-be Jobs API
  slug: lexgo-be-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-jobs-api-openapi.yml
- filename: lexgo-be-taxonomies-api-openapi.yml
  format: yaml
  label: lexgo-be Taxonomies API
  slug: lexgo-be-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-taxonomies-api-openapi.yml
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
  domain: lexgo.be
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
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
  domain: lexgo.lu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 13:22:43 2027 GMT
  host: www.lexgo.be
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 14:23:00 2027 GMT
  host: www.lexgo.lu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: lexgo-be Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lexgo-be, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: lexgo-be
provider_slug: lexgo-be
slug: lexgo-be-domain-security
source_filename: lexgo-be-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lexgo.be\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 13:22:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.lexgo.lu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:23:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lexgo.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lexgo.lu\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexgo-be/security/lexgo-be-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Board
- Legal News
- Legal Directory
- Talent Pool
- Trainings
- Legal Tools
---
