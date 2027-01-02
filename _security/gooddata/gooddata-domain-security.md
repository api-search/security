---
api_specs:
- filename: gooddata-dashboards-api-openapi.yml
  format: yaml
  label: GoodData Dashboards API
  slug: gooddata-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-dashboards-api-openapi.yml
- filename: gooddata-data-sources-api-openapi.yml
  format: yaml
  label: GoodData Data Sources API
  slug: gooddata-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-data-sources-api-openapi.yml
- filename: gooddata-execution-api-openapi.yml
  format: yaml
  label: GoodData Execution API
  slug: gooddata-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-execution-api-openapi.yml
- filename: gooddata-logical-data-model-api-openapi.yml
  format: yaml
  label: GoodData Logical Data Model API
  slug: gooddata-logical-data-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-logical-data-model-api-openapi.yml
- filename: gooddata-metrics-api-openapi.yml
  format: yaml
  label: GoodData Metrics API
  slug: gooddata-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-metrics-api-openapi.yml
- filename: gooddata-permissions-api-openapi.yml
  format: yaml
  label: GoodData Permissions API
  slug: gooddata-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-permissions-api-openapi.yml
- filename: gooddata-users-api-openapi.yml
  format: yaml
  label: GoodData Users API
  slug: gooddata-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-users-api-openapi.yml
- filename: gooddata-visualizations-api-openapi.yml
  format: yaml
  label: GoodData Visualizations API
  slug: gooddata-visualizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-visualizations-api-openapi.yml
- filename: gooddata-workspaces-api-openapi.yml
  format: yaml
  label: GoodData Workspaces API
  slug: gooddata-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooddata/openapi/gooddata-workspaces-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gooddata.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - slack
hosts:
- cert_expires: Jan 24 04:53:48 2027 GMT
  host: www.gooddata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoodData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoodData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoodData
provider_slug: gooddata
slug: gooddata-domain-security
source_filename: gooddata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gooddata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 04:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gooddata.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gooddata/security/gooddata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Business Intelligence
- Embedded Analytics
- Dashboards
- Data
---
