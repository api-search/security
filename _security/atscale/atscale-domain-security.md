---
api_specs:
- filename: atscale-aggregates-api-openapi.yml
  format: yaml
  label: Atscale Aggregates API
  slug: atscale-aggregates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-aggregates-api-openapi.yml
- filename: atscale-atscale-api-api-openapi.yml
  format: yaml
  label: Atscale Atscale API
  slug: atscale-atscale-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-atscale-api-api-openapi.yml
- filename: atscale-catalogs-api-openapi.yml
  format: yaml
  label: Atscale Catalogs API
  slug: atscale-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-catalogs-api-openapi.yml
- filename: atscale-data-warehouses-api-openapi.yml
  format: yaml
  label: Atscale Data Warehouses API
  slug: atscale-data-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-data-warehouses-api-openapi.yml
- filename: atscale-default-api-openapi.yml
  format: yaml
  label: Atscale Default API
  slug: atscale-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-default-api-openapi.yml
- filename: atscale-org-api-openapi.yml
  format: yaml
  label: Atscale Org API
  slug: atscale-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-org-api-openapi.yml
- filename: atscale-orgs-api-openapi.yml
  format: yaml
  label: Atscale Orgs API
  slug: atscale-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-orgs-api-openapi.yml
- filename: atscale-query-api-openapi.yml
  format: yaml
  label: Atscale Query API
  slug: atscale-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-query-api-openapi.yml
- filename: atscale-sessiontoken-api-openapi.yml
  format: yaml
  label: Atscale Sessiontoken API
  slug: atscale-sessiontoken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-sessiontoken-api-openapi.yml
- filename: atscale-soap-api-openapi.yml
  format: yaml
  label: Atscale Soap API
  slug: atscale-soap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atscale/openapi/atscale-soap-api-openapi.yml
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
  domain: atscale.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 18 15:17:39 2027 GMT
  host: www.atscale.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 08:17:16 2027 GMT
  host: documentation.atscale.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: atscale-node-01.docker.infra.atscale.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atscale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atscale, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Atscale
provider_slug: atscale
slug: atscale-domain-security
source_filename: atscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:17:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documentation.atscale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 08:17:16 2027 GMT\n  hsts: null\n- host: atscale-node-01.docker.infra.atscale.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: atscale.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atscale/security/atscale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Business Intelligence
- Data Integration
- Artificial Intelligence
- Semantic Layer
---
