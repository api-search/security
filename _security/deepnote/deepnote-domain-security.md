---
api_specs:
- filename: deepnote-execute-v1-api-openapi.yml
  format: yaml
  label: Deepnote Execute (v1) API
  slug: deepnote-execute-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepnote/openapi/deepnote-execute-v1-api-openapi.yml
- filename: deepnote-me-api-openapi.yml
  format: yaml
  label: Deepnote Me API
  slug: deepnote-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepnote/openapi/deepnote-me-api-openapi.yml
- filename: deepnote-notebooks-api-openapi.yml
  format: yaml
  label: Deepnote Notebooks API
  slug: deepnote-notebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepnote/openapi/deepnote-notebooks-api-openapi.yml
- filename: deepnote-projects-api-openapi.yml
  format: yaml
  label: Deepnote Projects API
  slug: deepnote-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepnote/openapi/deepnote-projects-api-openapi.yml
- filename: deepnote-runs-api-openapi.yml
  format: yaml
  label: Deepnote Runs API
  slug: deepnote-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepnote/openapi/deepnote-runs-api-openapi.yml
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
  domain: deepnote.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jul  3 10:34:18 2027 GMT
  host: deepnote.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 13:25:39 2027 GMT
  host: api.deepnote.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Deepnote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deepnote, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Deepnote
provider_slug: deepnote
slug: deepnote-domain-security
source_filename: deepnote-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deepnote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 10:34:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.deepnote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:25:39 2027 GMT\n  hsts: null\ndomains:\n- domain: deepnote.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepnote/security/deepnote-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Science
- Notebooks
- Analytics
- Collaboration
- Data Apps
---
