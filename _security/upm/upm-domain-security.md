---
api_specs:
- filename: upm-export-api-openapi.yml
  format: yaml
  label: Universiti Putra Malaysia Export API
  slug: upm-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upm/openapi/upm-export-api-openapi.yml
- filename: upm-oai-pmh-api-openapi.yml
  format: yaml
  label: Universiti Putra Malaysia OAI PMH API
  slug: upm-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upm/openapi/upm-oai-pmh-api-openapi.yml
- filename: upm-rest-api-openapi.yml
  format: yaml
  label: Universiti Putra Malaysia REST API
  slug: upm-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upm/openapi/upm-rest-api-openapi.yml
- filename: upm-search-api-openapi.yml
  format: yaml
  label: Universiti Putra Malaysia Search API
  slug: upm-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upm/openapi/upm-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upm.edu.my
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - globalsign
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
  domain: edugain.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: upm.edu.my
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 12:42:33 2027 GMT
  host: idf.upm.edu.my
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:02:33 2027 GMT
  host: technical.edugain.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Universiti Putra Malaysia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universiti Putra Malaysia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Universiti Putra Malaysia
provider_slug: upm
slug: upm-domain-security
source_filename: upm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upm.edu.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: idf.upm.edu.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:42:33 2027 GMT\n  hsts: null\n- host: technical.edugain.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:02:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: upm.edu.my\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - globalsign\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: edugain.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upm/security/upm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Malaysia
- Public Research University
- Research Data
- Institutional Repository
- Open Access
- OAI-PMH
- Identity Federation
- Shibboleth
- Agriculture
- Scholarly Publishing
---
