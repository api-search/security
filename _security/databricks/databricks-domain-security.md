---
api_specs:
- filename: databricks-clusters-api-openapi.yml
  format: yaml
  label: Databricks Clusters API
  slug: databricks-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databricks/openapi/databricks-clusters-api-openapi.yml
- filename: databricks-jobs-api-openapi.yml
  format: yaml
  label: Databricks Jobs API
  slug: databricks-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databricks/openapi/databricks-jobs-api-openapi.yml
- filename: databricks-workspace-api-openapi.yml
  format: yaml
  label: Databricks Workspace API
  slug: databricks-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databricks/openapi/databricks-workspace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "rapidssl.com"
  - 0 issue "stratossl.digitalcertvalidation.com"
  - 0 issue "thawte.com"
  - 0 issue "volusion.digitalcertvalidation.com"
  - 0 issue "www.digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: databricks.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - notion
  - openai
hosts:
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: www.databricks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: docs.databricks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Databricks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Databricks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Databricks
provider_slug: databricks
slug: databricks-domain-security
source_filename: databricks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.databricks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.databricks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: databricks.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"rapidssl.com\"\n  - 0 issue \"stratossl.digitalcertvalidation.com\"\n  - 0 issue \"thawte.com\"\n  - 0 issue \"volusion.digitalcertvalidation.com\"\n  - 0 issue \"www.digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - notion\n\
  \  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/databricks/security/databricks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cleanroom
- Databricks
- Artificial Intelligence
- Analytics
- Apache Spark
- Big Data
- Cloud Computing
- Data
- Data Analytics
- Data Engineering
- Data Governance
- Delta Lake
- Delta Sharing
- ETL
- Lakehouse
- Machine Learning
- MLflow
- Model Serving
- Security
- SQL
- Unity Catalog
- Vector Search
- Visualize
- Data Catalog
---
