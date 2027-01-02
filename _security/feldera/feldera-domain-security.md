---
api_specs:
- filename: feldera-input-connectors-api-openapi.yml
  format: yaml
  label: Feldera Input Connectors API
  slug: feldera-input-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feldera/openapi/feldera-input-connectors-api-openapi.yml
- filename: feldera-metrics-debugging-api-openapi.yml
  format: yaml
  label: Feldera Metrics & Debugging API
  slug: feldera-metrics-debugging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feldera/openapi/feldera-metrics-debugging-api-openapi.yml
- filename: feldera-output-connectors-api-openapi.yml
  format: yaml
  label: Feldera Output Connectors API
  slug: feldera-output-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feldera/openapi/feldera-output-connectors-api-openapi.yml
- filename: feldera-pipeline-crud-api-openapi.yml
  format: yaml
  label: Feldera Pipeline CRUD API
  slug: feldera-pipeline-crud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feldera/openapi/feldera-pipeline-crud-api-openapi.yml
- filename: feldera-pipeline-lifecycle-api-openapi.yml
  format: yaml
  label: Feldera Pipeline Lifecycle API
  slug: feldera-pipeline-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feldera/openapi/feldera-pipeline-lifecycle-api-openapi.yml
- filename: feldera-platform-api-openapi.yml
  format: yaml
  label: Feldera Platform API
  slug: feldera-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feldera/openapi/feldera-platform-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild ";"
  - 128 iodef "mailto:security@feldera.com"
  - 128 issue "amazon.com"
  - 128 issue "letsencrypt.org"
  - 128 issue "pki.goog"
  - 128 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: feldera.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
hosts:
- cert_expires: Jan 19 14:46:26 2027 GMT
  host: www.feldera.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 16:46:19 2027 GMT
  host: docs.feldera.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 14:37:39 2027 GMT
  host: try.feldera.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Feldera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feldera, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Feldera
provider_slug: feldera
slug: feldera-domain-security
source_filename: feldera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.feldera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 14:46:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.feldera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:46:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: try.feldera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:37:39 2027 GMT\n  hsts: false\ndomains:\n- domain: feldera.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \";\"\n  - 128 iodef \"mailto:security@feldera.com\"\n  - 128 issue \"amazon.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"pki.goog\"\n  - 128 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  -\
  \ apple\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feldera/security/feldera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Infrastructure
- Streaming
- SQL
- Incremental View Maintenance
- Real-Time Analytics
- Change Data Capture
- Materialized Views
- Data Pipeline
---
