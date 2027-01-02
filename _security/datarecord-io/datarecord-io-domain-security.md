---
api_specs:
- filename: datarecord-io-category-api-api-openapi.yml
  format: yaml
  label: DataRecord Category API
  slug: datarecord-io-category-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-category-api-api-openapi.yml
- filename: datarecord-io-changes-api-openapi.yml
  format: yaml
  label: DataRecord Changes API
  slug: datarecord-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-changes-api-openapi.yml
- filename: datarecord-io-datarecord-api-api-openapi.yml
  format: yaml
  label: DataRecord DataRecord API
  slug: datarecord-io-datarecord-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-datarecord-api-api-openapi.yml
- filename: datarecord-io-datasets-api-openapi.yml
  format: yaml
  label: DataRecord Datasets API
  slug: datarecord-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-datasets-api-openapi.yml
- filename: datarecord-io-demo-api-openapi.yml
  format: yaml
  label: DataRecord Demo API
  slug: datarecord-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-demo-api-openapi.yml
- filename: datarecord-io-export-api-openapi.yml
  format: yaml
  label: DataRecord Export API
  slug: datarecord-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-export-api-openapi.yml
- filename: datarecord-io-history-api-openapi.yml
  format: yaml
  label: DataRecord History API
  slug: datarecord-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-history-api-openapi.yml
- filename: datarecord-io-meta-api-openapi.yml
  format: yaml
  label: DataRecord Meta API
  slug: datarecord-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-meta-api-openapi.yml
- filename: datarecord-io-search-api-openapi.yml
  format: yaml
  label: DataRecord Search API
  slug: datarecord-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-search-api-openapi.yml
- filename: datarecord-io-stats-api-openapi.yml
  format: yaml
  label: DataRecord Stats API
  slug: datarecord-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datarecord.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 13:55:09 2027 GMT
  host: datarecord.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DataRecord Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataRecord, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataRecord
provider_slug: datarecord-io
slug: datarecord-io-domain-security
source_filename: datarecord-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datarecord.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:55:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: datarecord.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datarecord-io/security/datarecord-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web Data
- Datasets
- Price Data
- Job Postings
- Real Estate
- MCP
- Data Marketplace
---
