---
api_specs:
- filename: table-format-commits-api-openapi.yml
  format: yaml
  label: Table Format Commits API
  slug: table-format-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/table-format/openapi/table-format-commits-api-openapi.yml
- filename: table-format-configuration-api-openapi.yml
  format: yaml
  label: Table Format Configuration API
  slug: table-format-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/table-format/openapi/table-format-configuration-api-openapi.yml
- filename: table-format-namespaces-api-openapi.yml
  format: yaml
  label: Table Format Namespaces API
  slug: table-format-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/table-format/openapi/table-format-namespaces-api-openapi.yml
- filename: table-format-tables-api-openapi.yml
  format: yaml
  label: Table Format Tables API
  slug: table-format-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/table-format/openapi/table-format-tables-api-openapi.yml
- filename: table-format-views-api-openapi.yml
  format: yaml
  label: Table Format Views API
  slug: table-format-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/table-format/openapi/table-format-views-api-openapi.yml
- filename: table-format-oauth2-api-openapi.yml
  format: yaml
  label: Table Format O Auth2 API
  slug: table-format-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/table-format/openapi/table-format-oauth2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: delta.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 10:36:29 2027 GMT
  host: delta.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: hudi.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: iceberg.apache.org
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
name: Table Format Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Table Format, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Table Format
provider_slug: table-format
slug: table-format-domain-security
source_filename: table-format-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delta.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hudi.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: iceberg.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: delta.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apache.org\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/table-format/security/table-format-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Lakehouse
- Open Table Format
- Apache Iceberg
- Delta Lake
- Apache Hudi
- Data Lake
- ACID Transactions
- Schema Evolution
- Time Travel
---
