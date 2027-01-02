---
api_specs:
- filename: amazon-forecast-dataset-groups-api-openapi.yml
  format: yaml
  label: Amazon Forecast Dataset Groups API
  slug: amazon-forecast-dataset-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-dataset-groups-api-openapi.yml
- filename: amazon-forecast-datasets-api-openapi.yml
  format: yaml
  label: Amazon Forecast Datasets API
  slug: amazon-forecast-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-datasets-api-openapi.yml
- filename: amazon-forecast-export-jobs-api-openapi.yml
  format: yaml
  label: Amazon Forecast Export Jobs API
  slug: amazon-forecast-export-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-export-jobs-api-openapi.yml
- filename: amazon-forecast-forecasts-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecasts API
  slug: amazon-forecast-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-forecasts-api-openapi.yml
- filename: amazon-forecast-predictors-api-openapi.yml
  format: yaml
  label: Amazon Forecast Predictors API
  slug: amazon-forecast-predictors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-predictors-api-openapi.yml
- filename: amazon-forecast-tags-api-openapi.yml
  format: yaml
  label: Amazon Forecast Tags API
  slug: amazon-forecast-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-tags-api-openapi.yml
- filename: amazon-forecast-dataset-import-job-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Dataset Import Job API
  slug: amazon-forecast-dataset-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-dataset-import-job-api-openapi.yml
- filename: amazon-forecast-explainability-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Explainability API
  slug: amazon-forecast-explainability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-explainability-api-openapi.yml
- filename: amazon-forecast-explainability-export-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Explainability Export API
  slug: amazon-forecast-explainability-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-explainability-export-api-openapi.yml
- filename: amazon-forecast-forecast-export-job-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Forecast Export Job API
  slug: amazon-forecast-forecast-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-forecast-export-job-api-openapi.yml
- filename: amazon-forecast-monitor-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Monitor API
  slug: amazon-forecast-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-monitor-api-openapi.yml
- filename: amazon-forecast-operations-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Operations API
  slug: amazon-forecast-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-operations-api-openapi.yml
- filename: amazon-forecast-predictor-backtest-export-job-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Predictor Backtest Export Job API
  slug: amazon-forecast-predictor-backtest-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-predictor-backtest-export-job-api-openapi.yml
- filename: amazon-forecast-resource-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast Resource API
  slug: amazon-forecast-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-resource-api-openapi.yml
- filename: amazon-forecast-what-if-analysis-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast What If Analysis API
  slug: amazon-forecast-what-if-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-what-if-analysis-api-openapi.yml
- filename: amazon-forecast-what-if-forecast-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast What If Forecast API
  slug: amazon-forecast-what-if-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-what-if-forecast-api-openapi.yml
- filename: amazon-forecast-what-if-forecast-export-api-openapi.yml
  format: yaml
  label: Amazon Forecast Forecast What If Forecast Export API
  slug: amazon-forecast-what-if-forecast-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-forecast/openapi/amazon-forecast-what-if-forecast-export-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: forecast.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Forecast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Forecast, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Forecast
provider_slug: amazon-forecast
slug: amazon-forecast-domain-security
source_filename: amazon-forecast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: forecast.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-forecast/security/amazon-forecast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Forecasting
- Machine Learning
- Predictive Analytics
- Time Series
---
