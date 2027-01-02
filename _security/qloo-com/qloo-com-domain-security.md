---
api_specs:
- filename: qloo-com-analysis-api-openapi.yml
  format: yaml
  label: Qloo Analysis API
  slug: qloo-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-analysis-api-openapi.yml
- filename: qloo-com-audiences-api-openapi.yml
  format: yaml
  label: Qloo Audiences API
  slug: qloo-com-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-audiences-api-openapi.yml
- filename: qloo-com-entities-api-openapi.yml
  format: yaml
  label: Qloo Entities API
  slug: qloo-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-entities-api-openapi.yml
- filename: qloo-com-info-api-openapi.yml
  format: yaml
  label: Qloo Info API
  slug: qloo-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-info-api-openapi.yml
- filename: qloo-com-insights-api-openapi.yml
  format: yaml
  label: Qloo Insights API
  slug: qloo-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-insights-api-openapi.yml
- filename: qloo-com-search-api-openapi.yml
  format: yaml
  label: Qloo Search API
  slug: qloo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-search-api-openapi.yml
- filename: qloo-com-tags-api-openapi.yml
  format: yaml
  label: Qloo Tags API
  slug: qloo-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-tags-api-openapi.yml
- filename: qloo-com-trends-api-openapi.yml
  format: yaml
  label: Qloo Trends API
  slug: qloo-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qloo.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 10 18:04:49 2027 GMT
  host: qloo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:02:50 2027 GMT
  host: docs.qloo.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.qloo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qloo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qloo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qloo
provider_slug: qloo-com
slug: qloo-com-domain-security
source_filename: qloo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qloo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:04:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.qloo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:02:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.qloo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qloo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qloo-com/security/qloo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cultural-Intelligence
- Data Analytics
- Personalization
---
