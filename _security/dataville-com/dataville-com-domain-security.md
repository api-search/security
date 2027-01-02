---
api_specs:
- filename: dataville-com-connected-sheets-api-openapi.yml
  format: yaml
  label: Dataville Connected sheets API
  slug: dataville-com-connected-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataville-com/openapi/dataville-com-connected-sheets-api-openapi.yml
- filename: dataville-com-data-sources-api-openapi.yml
  format: yaml
  label: Dataville Data sources API
  slug: dataville-com-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataville-com/openapi/dataville-com-data-sources-api-openapi.yml
- filename: dataville-com-export-and-sql-api-openapi.yml
  format: yaml
  label: Dataville Export and SQL API
  slug: dataville-com-export-and-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataville-com/openapi/dataville-com-export-and-sql-api-openapi.yml
- filename: dataville-com-usage-api-openapi.yml
  format: yaml
  label: Dataville Usage API
  slug: dataville-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataville-com/openapi/dataville-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dataville.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 19:47:06 2027 GMT
  host: dataville.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 17:07:35 2027 GMT
  host: docs.dataville.com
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
- cert_expires: Mar  3 18:46:51 2027 GMT
  host: api.dataville.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dataville Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dataville, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Dataville
provider_slug: dataville-com
slug: dataville-com-domain-security
source_filename: dataville-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dataville.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:47:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dataville.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:07:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dataville.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:46:51 2027 GMT\n  hsts: null\ndomains:\n- domain: dataville.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dataville-com/security/dataville-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data API
- AI Applications
- Financial Filings
- Research Data
- Knowledge Attribution
---
