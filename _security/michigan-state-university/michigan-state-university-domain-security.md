---
api_specs:
- filename: michigan-state-university-record-api-openapi.yml
  format: yaml
  label: MSU Libraries Catalog Record API
  slug: michigan-state-university-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/michigan-state-university/openapi/michigan-state-university-record-api-openapi.yml
- filename: michigan-state-university-search-api-openapi.yml
  format: yaml
  label: MSU Libraries Catalog Search API
  slug: michigan-state-university-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/michigan-state-university/openapi/michigan-state-university-search-api-openapi.yml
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
  domain: msu.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - openai
hosts:
- cert_expires: Mar 10 18:06:06 2027 GMT
  host: www.msu.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 22:38:06 2027 GMT
  host: catalog.lib.msu.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: d.lib.msu.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Michigan State University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Michigan State University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Michigan State University
provider_slug: michigan-state-university
slug: michigan-state-university-domain-security
source_filename: michigan-state-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.msu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 18:06:06 2027 GMT\n  hsts: false\n- host: catalog.lib.msu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:38:06 2027 GMT\n  hsts: null\n- host: d.lib.msu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: msu.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/michigan-state-university/security/michigan-state-university-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Land-Grant University
- Big Ten
- United States
- Michigan
- Library
- Library Catalog
- Digital Repository
- Metadata
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Computing
---
