---
api_specs:
- filename: tum-locations-api-openapi.yml
  format: yaml
  label: NavigaTUM
  slug: navigatum
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tum/openapi/tum-locations-api-openapi.yml
- filename: tum-menu-api-openapi.yml
  format: yaml
  label: eat-api — Munich Student Canteen Menus
  slug: eat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tum/openapi/tum-menu-api-openapi.yml
- filename: tum-campus-api-openapi.yml
  format: yaml
  label: Technical University of Munich Campus API
  slug: tum-campus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tum/openapi/tum-campus-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tum.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 10:45:34 2027 GMT
  host: www.tum.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 01:14:14 2027 GMT
  host: nav.tum.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 02:04:35 2027 GMT
  host: mediatum.ub.tum.de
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
name: Technical University of Munich Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Technical University of Munich, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Technical University of Munich
provider_slug: tum
slug: tum-domain-security
source_filename: tum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tum.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:45:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: nav.tum.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:14:14 2027 GMT\n  hsts: false\n- host: mediatum.ub.tum.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:04:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tum.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tum/security/tum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Germany
- Technical University
- Universities of Excellence
- Campus
- Course Catalog
- Identity Federation
- Research Repository
- Open Source
- Student Information System
---
