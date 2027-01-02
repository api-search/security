---
api_specs:
- filename: opencitations-authors-api-openapi.yml
  format: yaml
  label: OpenCitations Authors API
  slug: opencitations-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencitations/openapi/opencitations-authors-api-openapi.yml
- filename: opencitations-citations-api-openapi.yml
  format: yaml
  label: OpenCitations Citations API
  slug: opencitations-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencitations/openapi/opencitations-citations-api-openapi.yml
- filename: opencitations-editors-api-openapi.yml
  format: yaml
  label: OpenCitations Editors API
  slug: opencitations-editors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencitations/openapi/opencitations-editors-api-openapi.yml
- filename: opencitations-metadata-api-openapi.yml
  format: yaml
  label: OpenCitations Metadata API
  slug: opencitations-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencitations/openapi/opencitations-metadata-api-openapi.yml
- filename: opencitations-references-api-openapi.yml
  format: yaml
  label: OpenCitations References API
  slug: opencitations-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencitations/openapi/opencitations-references-api-openapi.yml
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
  domain: opencitations.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 23:02:54 2027 GMT
  host: opencitations.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:35:15 2027 GMT
  host: sparql.opencitations.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 15:46:35 2027 GMT
  host: api.opencitations.net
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
name: OpenCitations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenCitations, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenCitations
provider_slug: opencitations
slug: opencitations-domain-security
source_filename: opencitations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opencitations.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sparql.opencitations.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:35:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.opencitations.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:46:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: opencitations.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencitations/security/opencitations-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Citations
- Scholarly
- Research
- Open Science
- Bibliometrics
- DOI
- Academic
---
