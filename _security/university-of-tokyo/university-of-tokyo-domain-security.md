---
api_specs:
- filename: university-of-tokyo-iiif-api-openapi.yml
  format: yaml
  label: University of Tokyo Iiif API
  slug: university-of-tokyo-iiif-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-tokyo/openapi/university-of-tokyo-iiif-api-openapi.yml
- filename: university-of-tokyo-items-api-openapi.yml
  format: yaml
  label: University of Tokyo Items API
  slug: university-of-tokyo-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-tokyo/openapi/university-of-tokyo-items-api-openapi.yml
- filename: university-of-tokyo-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Tokyo Oai Pmh API
  slug: university-of-tokyo-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-tokyo/openapi/university-of-tokyo-oai-pmh-api-openapi.yml
- filename: university-of-tokyo-records-api-openapi.yml
  format: yaml
  label: University of Tokyo Records API
  slug: university-of-tokyo-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-tokyo/openapi/university-of-tokyo-records-api-openapi.yml
- filename: university-of-tokyo-search-api-openapi.yml
  format: yaml
  label: University of Tokyo Search API
  slug: university-of-tokyo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-tokyo/openapi/university-of-tokyo-search-api-openapi.yml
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
  domain: u-tokyo.ac.jp
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gakunin.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  6 03:03:05 2027 GMT
  host: www.u-tokyo.ac.jp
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
- cert_expires: Feb 27 14:50:33 2027 GMT
  host: www.gakunin.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 02:43:41 2027 GMT
  host: gidp.adm.u-tokyo.ac.jp
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Tokyo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Tokyo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Tokyo
provider_slug: university-of-tokyo
slug: university-of-tokyo-domain-security
source_filename: university-of-tokyo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.u-tokyo.ac.jp\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 03:03:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.gakunin.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:50:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gidp.adm.u-tokyo.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 02:43:41 2027 GMT\n  hsts: null\ndomains:\n- domain: u-tokyo.ac.jp\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: gakunin.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-tokyo/security/university-of-tokyo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Japan
- Public Research University
- Research Data
- Research Repository
- Library
- Digital Archives
- Identity Federation
- IIIF
- OAI-PMH
- Open Access
- Metadata
---
