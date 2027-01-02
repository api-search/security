---
api_specs:
- filename: productplan-bars-api-openapi.yml
  format: yaml
  label: ProductPlan Bars API
  slug: productplan-bars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-bars-api-openapi.yml
- filename: productplan-discovery-api-openapi.yml
  format: yaml
  label: ProductPlan Discovery API
  slug: productplan-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-discovery-api-openapi.yml
- filename: productplan-launches-api-openapi.yml
  format: yaml
  label: ProductPlan Launches API
  slug: productplan-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-launches-api-openapi.yml
- filename: productplan-roadmaps-api-openapi.yml
  format: yaml
  label: ProductPlan Roadmaps API
  slug: productplan-roadmaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-roadmaps-api-openapi.yml
- filename: productplan-status-api-openapi.yml
  format: yaml
  label: ProductPlan Status API
  slug: productplan-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-status-api-openapi.yml
- filename: productplan-strategy-api-openapi.yml
  format: yaml
  label: ProductPlan Strategy API
  slug: productplan-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-strategy-api-openapi.yml
- filename: productplan-teams-api-openapi.yml
  format: yaml
  label: ProductPlan Teams API
  slug: productplan-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-teams-api-openapi.yml
- filename: productplan-users-api-openapi.yml
  format: yaml
  label: ProductPlan Users API
  slug: productplan-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productplan/openapi/productplan-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: productplan.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 11 12:13:58 2027 GMT
  host: www.productplan.com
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
- cert_expires: Jan 29 04:56:55 2027 GMT
  host: docs.productplan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: app.productplan.com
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
name: ProductPlan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProductPlan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ProductPlan
provider_slug: productplan
slug: productplan-domain-security
source_filename: productplan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.productplan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:13:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.productplan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:56:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.productplan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: productplan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productplan/security/productplan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Roadmapping
- Product Management
- OKRs
- Roadmaps
- Features
- Product Strategy
- Launches
- Discovery
- Integration
---
