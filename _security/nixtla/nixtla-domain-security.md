---
api_specs:
- filename: nixtla-anomaly-detection-api-openapi.yml
  format: yaml
  label: Nixtla Anomaly Detection API
  slug: nixtla-anomaly-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-anomaly-detection-api-openapi.yml
- filename: nixtla-cross-validation-api-openapi.yml
  format: yaml
  label: Nixtla Cross Validation API
  slug: nixtla-cross-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-cross-validation-api-openapi.yml
- filename: nixtla-excluded-api-openapi.yml
  format: yaml
  label: Nixtla Excluded API
  slug: nixtla-excluded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-excluded-api-openapi.yml
- filename: nixtla-finetune-api-openapi.yml
  format: yaml
  label: Nixtla Finetune API
  slug: nixtla-finetune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-finetune-api-openapi.yml
- filename: nixtla-finetuned-models-api-openapi.yml
  format: yaml
  label: Nixtla Finetuned Models API
  slug: nixtla-finetuned-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-finetuned-models-api-openapi.yml
- filename: nixtla-forecast-api-openapi.yml
  format: yaml
  label: Nixtla Forecast API
  slug: nixtla-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-forecast-api-openapi.yml
- filename: nixtla-online-anomaly-detection-api-openapi.yml
  format: yaml
  label: Nixtla Online Anomaly Detection API
  slug: nixtla-online-anomaly-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-online-anomaly-detection-api-openapi.yml
- filename: nixtla-validate-api-key-api-openapi.yml
  format: yaml
  label: Nixtla Validate Api Key API
  slug: nixtla-validate-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nixtla/openapi/nixtla-validate-api-key-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild ";"
  - 0 iodef "mailto:support@nixtla.io"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: nixtla.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Feb  5 20:03:17 2027 GMT
  host: nixtla.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 01:06:04 2027 GMT
  host: www.nixtla.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:36:40 2027 GMT
  host: api.nixtla.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nixtla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nixtla, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Nixtla
provider_slug: nixtla
slug: nixtla-domain-security
source_filename: nixtla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nixtla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:03:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.nixtla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:06:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nixtla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:36:40 2027 GMT\n  hsts: null\ndomains:\n- domain: nixtla.io\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:support@nixtla.io\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nixtla/security/nixtla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Time Series
- Forecasting
- Anomaly Detection
- Machine Learning
- Artificial Intelligence
- Foundation Models
- Predictive Analytics
- Data Science
---
