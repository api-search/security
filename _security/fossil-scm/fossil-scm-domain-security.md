---
api_specs:
- filename: fossil-scm-home-api-openapi.yml
  format: yaml
  label: Fossil SCM Home API
  slug: fossil-scm-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fossil-scm/openapi/fossil-scm-home-api-openapi.yml
- filename: fossil-scm-json-api-openapi.yml
  format: yaml
  label: Fossil SCM JSON API
  slug: fossil-scm-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fossil-scm/openapi/fossil-scm-json-api-openapi.yml
- filename: fossil-scm-wikis-api-openapi.yml
  format: yaml
  label: Fossil SCM Wikis API
  slug: fossil-scm-wikis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fossil-scm/openapi/fossil-scm-wikis-api-openapi.yml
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
  domain: fossil-scm.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wanderinghorse.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 14:56:24 2027 GMT
  host: fossil-scm.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 10:48:37 2027 GMT
  host: fossil.wanderinghorse.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fossil SCM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fossil SCM, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fossil SCM
provider_slug: fossil-scm
slug: fossil-scm-domain-security
source_filename: fossil-scm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fossil-scm.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:56:24 2027 GMT\n  hsts: false\n- host: fossil.wanderinghorse.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:48:37 2027 GMT\n  hsts: false\ndomains:\n- domain: fossil-scm.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wanderinghorse.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fossil-scm/security/fossil-scm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Version Control
- Open Source
- SCM
- Distributed
- Configuration Management
---
