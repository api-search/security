---
api_specs:
- filename: cloudchipr-accounts-api-openapi.yml
  format: yaml
  label: CloudChipr Accounts API
  slug: cloudchipr-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-accounts-api-openapi.yml
- filename: cloudchipr-budgets-api-openapi.yml
  format: yaml
  label: CloudChipr Budgets API
  slug: cloudchipr-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-budgets-api-openapi.yml
- filename: cloudchipr-categories-api-openapi.yml
  format: yaml
  label: CloudChipr Categories API
  slug: cloudchipr-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-categories-api-openapi.yml
- filename: cloudchipr-custom-data-api-openapi.yml
  format: yaml
  label: CloudChipr Custom Data API
  slug: cloudchipr-custom-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-custom-data-api-openapi.yml
- filename: cloudchipr-dashboards-api-openapi.yml
  format: yaml
  label: CloudChipr Dashboards API
  slug: cloudchipr-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-dashboards-api-openapi.yml
- filename: cloudchipr-filters-api-openapi.yml
  format: yaml
  label: CloudChipr Filters API
  slug: cloudchipr-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-filters-api-openapi.yml
- filename: cloudchipr-regions-api-openapi.yml
  format: yaml
  label: CloudChipr Regions API
  slug: cloudchipr-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-regions-api-openapi.yml
- filename: cloudchipr-resource-explorer-api-openapi.yml
  format: yaml
  label: CloudChipr Resource Explorer API
  slug: cloudchipr-resource-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-resource-explorer-api-openapi.yml
- filename: cloudchipr-resources-api-openapi.yml
  format: yaml
  label: CloudChipr Resources API
  slug: cloudchipr-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-resources-api-openapi.yml
- filename: cloudchipr-savings-opportunities-api-openapi.yml
  format: yaml
  label: CloudChipr Savings Opportunities API
  slug: cloudchipr-savings-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-savings-opportunities-api-openapi.yml
- filename: cloudchipr-widgets-api-openapi.yml
  format: yaml
  label: CloudChipr Widgets API
  slug: cloudchipr-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-widgets-api-openapi.yml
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
  domain: cloudchipr.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 22:20:27 2027 GMT
  host: cloudchipr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 21:00:40 2027 GMT
  host: docs.cloudchipr.com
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
- cert_expires: Mar  3 14:56:12 2027 GMT
  host: mcp.cloudchipr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CloudChipr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudChipr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CloudChipr
provider_slug: cloudchipr
slug: cloudchipr-domain-security
source_filename: cloudchipr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudchipr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:20:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cloudchipr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:00:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.cloudchipr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 14:56:12 2027 GMT\n  hsts: null\ndomains:\n- domain: cloudchipr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudchipr/security/cloudchipr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Microsoft Azure
- Cloud Cost Management
- Cost Optimization
- FinOps
- GCP
- Multi-Cloud
- Resource Cleanup
- Rightsizing
---
