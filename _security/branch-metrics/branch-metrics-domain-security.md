---
api_specs:
- filename: branch-metrics-analytics-api-openapi.yml
  format: yaml
  label: Branch Metrics Analytics API
  slug: branch-metrics-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/branch-metrics/openapi/branch-metrics-analytics-api-openapi.yml
- filename: branch-metrics-app-api-openapi.yml
  format: yaml
  label: Branch Metrics App API
  slug: branch-metrics-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/branch-metrics/openapi/branch-metrics-app-api-openapi.yml
- filename: branch-metrics-branch-metrics-api-api-openapi.yml
  format: yaml
  label: Branch Metrics Branch Metrics API
  slug: branch-metrics-branch-metrics-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/branch-metrics/openapi/branch-metrics-branch-metrics-api-api-openapi.yml
- filename: branch-metrics-event-api-openapi.yml
  format: yaml
  label: Branch Metrics Event API
  slug: branch-metrics-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/branch-metrics/openapi/branch-metrics-event-api-openapi.yml
- filename: branch-metrics-img1-api-openapi.yml
  format: yaml
  label: Branch Metrics Img1 API
  slug: branch-metrics-img1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/branch-metrics/openapi/branch-metrics-img1-api-openapi.yml
- filename: branch-metrics-query-api-openapi.yml
  format: yaml
  label: Branch Metrics Query API
  slug: branch-metrics-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/branch-metrics/openapi/branch-metrics-query-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: branch.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - notion
hosts:
- cert_expires: Feb 15 09:45:10 2027 GMT
  host: www.branch.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 01:01:05 2027 GMT
  host: help.branch.io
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
- cert_expires: May 15 23:59:59 2027 GMT
  host: api2.branch.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Branch Metrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Branch Metrics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Branch Metrics
provider_slug: branch-metrics
slug: branch-metrics-domain-security
source_filename: branch-metrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.branch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:45:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.branch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:01:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api2.branch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: branch.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/branch-metrics/security/branch-metrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile
- Attribution
- Deep Linking
- Marketing
- Analytics
- Artificial Intelligence
---
