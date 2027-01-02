---
api_specs:
- filename: abbyy-catalogrecords-api-openapi.yml
  format: yaml
  label: ABBYY Catalog Records API
  slug: abbyy-catalogrecords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-catalogrecords-api-openapi.yml
- filename: abbyy-catalogs-api-openapi.yml
  format: yaml
  label: ABBYY Catalogs API
  slug: abbyy-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-catalogs-api-openapi.yml
- filename: abbyy-invites-api-openapi.yml
  format: yaml
  label: ABBYY Invites API
  slug: abbyy-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-invites-api-openapi.yml
- filename: abbyy-report-api-openapi.yml
  format: yaml
  label: ABBYY Report API
  slug: abbyy-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-report-api-openapi.yml
- filename: abbyy-report-v1-api-openapi.yml
  format: yaml
  label: ABBYY Report v1 API
  slug: abbyy-report-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-report-v1-api-openapi.yml
- filename: abbyy-skills-api-openapi.yml
  format: yaml
  label: ABBYY Skills API
  slug: abbyy-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-skills-api-openapi.yml
- filename: abbyy-transactions-api-openapi.yml
  format: yaml
  label: ABBYY Transactions API
  slug: abbyy-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-transactions-api-openapi.yml
- filename: abbyy-transaction-documents-api-openapi.yml
  format: yaml
  label: ABBYY Transaction Documents API
  slug: abbyy-transaction-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abbyy/openapi/abbyy-transaction-documents-api-openapi.yml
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
  domain: abbyy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - slack
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flexicapture.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 17 13:41:42 2027 GMT
  host: www.abbyy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:38:48 2027 GMT
  host: docs.abbyy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 31 09:47:40 2027 GMT
  host: api-us.flexicapture.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ABBYY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ABBYY, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ABBYY
provider_slug: abbyy
slug: abbyy-domain-security
source_filename: abbyy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abbyy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:41:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.abbyy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:38:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-us.flexicapture.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 31 09:47:40 2027 GMT\n  hsts: null\ndomains:\n- domain: abbyy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: flexicapture.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abbyy/security/abbyy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Automation
- Document Processing
- OCR
- Intelligent Document Processing
- Data Extraction
- Process Intelligence
- MCP
- Agent Skills
- RPA
- Enterprise Automation
- A2A
---
