---
api_specs:
- filename: bluebeam-documents-api-openapi.yml
  format: yaml
  label: bluebeam Documents API
  slug: bluebeam-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluebeam/openapi/bluebeam-documents-api-openapi.yml
- filename: bluebeam-markups-api-openapi.yml
  format: yaml
  label: bluebeam Markups API
  slug: bluebeam-markups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluebeam/openapi/bluebeam-markups-api-openapi.yml
- filename: bluebeam-sessions-api-openapi.yml
  format: yaml
  label: bluebeam Sessions API
  slug: bluebeam-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluebeam/openapi/bluebeam-sessions-api-openapi.yml
- filename: bluebeam-users-api-openapi.yml
  format: yaml
  label: bluebeam Users API
  slug: bluebeam-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluebeam/openapi/bluebeam-users-api-openapi.yml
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
  domain: bluebeam.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - postman
  - twilio
hosts:
- cert_expires: Feb 11 03:07:56 2027 GMT
  host: www.bluebeam.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: developers.bluebeam.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: api.bluebeam.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bluebeam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bluebeam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bluebeam
provider_slug: bluebeam
slug: bluebeam-domain-security
source_filename: bluebeam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bluebeam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:07:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.bluebeam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.bluebeam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: bluebeam.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - postman\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bluebeam/security/bluebeam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction
- PDF
- Project Management
- Documents
- Construction Software
- Collaboration
- Architecture
- Engineering
- General Contractors
- Subcontractors
- Document Management
- Artificial Intelligence
---
