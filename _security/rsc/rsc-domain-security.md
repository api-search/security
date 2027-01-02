---
api_specs:
- filename: rsc-filter-api-openapi.yml
  format: yaml
  label: RSC Filter API
  slug: rsc-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsc/openapi/rsc-filter-api-openapi.yml
- filename: rsc-lookups-api-openapi.yml
  format: yaml
  label: RSC Lookups API
  slug: rsc-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsc/openapi/rsc-lookups-api-openapi.yml
- filename: rsc-records-api-openapi.yml
  format: yaml
  label: RSC Records API
  slug: rsc-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsc/openapi/rsc-records-api-openapi.yml
- filename: rsc-tools-api-openapi.yml
  format: yaml
  label: RSC Tools API
  slug: rsc-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsc/openapi/rsc-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rsc.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Feb 20 10:49:21 2027 GMT
  host: rsc.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: developer.rsc.org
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
- cert_expires: May 19 10:14:41 2027 GMT
  host: api.rsc.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RSC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RSC, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RSC
provider_slug: rsc
slug: rsc-domain-security
source_filename: rsc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rsc.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 10:49:21 2027 GMT\n  hsts: null\n- host: developer.rsc.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rsc.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 10:14:41 2027 GMT\n  hsts: null\ndomains:\n- domain: rsc.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 2\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rsc/security/rsc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chemistry
- Cheminformatics
- Chemical Data
- Science
---
