---
api_specs:
- filename: victoriametrics-admin-api-openapi.yml
  format: yaml
  label: VictoriaMetrics Admin API
  slug: victoriametrics-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoriametrics/openapi/victoriametrics-admin-api-openapi.yml
- filename: victoriametrics-export-api-openapi.yml
  format: yaml
  label: VictoriaMetrics Export API
  slug: victoriametrics-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoriametrics/openapi/victoriametrics-export-api-openapi.yml
- filename: victoriametrics-import-api-openapi.yml
  format: yaml
  label: VictoriaMetrics Import API
  slug: victoriametrics-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoriametrics/openapi/victoriametrics-import-api-openapi.yml
- filename: victoriametrics-query-api-openapi.yml
  format: yaml
  label: VictoriaMetrics Query API
  slug: victoriametrics-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoriametrics/openapi/victoriametrics-query-api-openapi.yml
- filename: victoriametrics-third-party-api-openapi.yml
  format: yaml
  label: VictoriaMetrics Third-Party API
  slug: victoriametrics-third-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoriametrics/openapi/victoriametrics-third-party-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:security@victoriametrics.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  - 0 issue "amazonaws.com"
  - 0 issue "certainly.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: victoriametrics.com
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
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb  3 06:50:56 2027 GMT
  host: victoriametrics.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 09:22:21 2027 GMT
  host: docs.victoriametrics.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VictoriaMetrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VictoriaMetrics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: VictoriaMetrics
provider_slug: victoriametrics
slug: victoriametrics-domain-security
source_filename: victoriametrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: victoriametrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:50:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.victoriametrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:22:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: victoriametrics.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:security@victoriametrics.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"certainly.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/victoriametrics/security/victoriametrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Database
- Time Series
- Monitoring
- Open Source
- Prometheus
- PromQL
- MetricsQL
- Observability
---
