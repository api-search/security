---
api_specs:
- filename: curtin-countries-api-openapi.yml
  format: yaml
  label: Curtin University Countries API
  slug: curtin-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curtin/openapi/curtin-countries-api-openapi.yml
- filename: curtin-institutions-api-openapi.yml
  format: yaml
  label: Curtin University Institutions API
  slug: curtin-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curtin/openapi/curtin-institutions-api-openapi.yml
- filename: curtin-search-api-openapi.yml
  format: yaml
  label: Curtin University Search API
  slug: curtin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curtin/openapi/curtin-search-api-openapi.yml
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
  domain: curtin.edu.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coki.ac
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 15 23:59:59 2027 GMT
  host: www.curtin.edu.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 05:29:39 2027 GMT
  host: open.coki.ac
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: auth.lis.curtin.edu.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Curtin University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curtin University, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Curtin University
provider_slug: curtin
slug: curtin-domain-security
source_filename: curtin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.curtin.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:59:59 2027 GMT\n  hsts: false\n- host: open.coki.ac\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 05:29:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: auth.lis.curtin.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: curtin.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: coki.ac\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curtin/security/curtin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Open Access
- Open Data
- Course Catalog
- Library
- Identity Federation
- Research Data
- Australia
- Western Australia
- Australian Technology Network
---
