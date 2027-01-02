---
api_specs:
- filename: datavant-configuration-api-openapi.yml
  format: yaml
  label: Datavant Configuration API
  slug: datavant-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-configuration-api-openapi.yml
- filename: datavant-documents-api-openapi.yml
  format: yaml
  label: Datavant Documents API
  slug: datavant-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-documents-api-openapi.yml
- filename: datavant-order-queries-api-openapi.yml
  format: yaml
  label: Datavant Order Queries API
  slug: datavant-order-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-order-queries-api-openapi.yml
- filename: datavant-orders-api-openapi.yml
  format: yaml
  label: Datavant Orders API
  slug: datavant-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-orders-api-openapi.yml
- filename: datavant-prematch-api-openapi.yml
  format: yaml
  label: Datavant Prematch API
  slug: datavant-prematch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-prematch-api-openapi.yml
- filename: datavant-projects-api-openapi.yml
  format: yaml
  label: Datavant Projects API
  slug: datavant-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-projects-api-openapi.yml
- filename: datavant-visits-api-openapi.yml
  format: yaml
  label: Datavant Visits API
  slug: datavant-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-visits-api-openapi.yml
- filename: datavant-oauth2-api-openapi.yml
  format: yaml
  label: Datavant Oauth2 API
  slug: datavant-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavant/openapi/datavant-oauth2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: datavant.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: datavant.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 04:20:20 2027 GMT
  host: www.datavant.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: developer.datavant.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: api.datavant.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Datavant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datavant, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Datavant
provider_slug: datavant
slug: datavant-domain-security
source_filename: datavant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datavant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:20:20 2027 GMT\n  hsts: false\n- host: developer.datavant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: api.datavant.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: datavant.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: datavant.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datavant/security/datavant-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Healthcare
- United States
- Interoperability
- Health Data
- De-Identification
- Tokenization
- Real-World Data
- Record Retrieval
- Data Connectivity
- Life Sciences
- HIPAA
- Medical Records
- Release of Information
- Privacy
- OAuth
- Health Information Exchange
- Authentication
---
