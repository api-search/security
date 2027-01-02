---
api_specs:
- filename: dremio-intelligent-lakehouse-platform-authentication-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Authentication API
  slug: dremio-intelligent-lakehouse-platform-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-authentication-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-catalog-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Catalog API
  slug: dremio-intelligent-lakehouse-platform-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-catalog-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-jobs-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Jobs API
  slug: dremio-intelligent-lakehouse-platform-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-jobs-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-pat-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform PAT API
  slug: dremio-intelligent-lakehouse-platform-pat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-pat-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-reflections-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Reflections API
  slug: dremio-intelligent-lakehouse-platform-reflections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-reflections-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-roles-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Roles API
  slug: dremio-intelligent-lakehouse-platform-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-roles-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-scripts-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Scripts API
  slug: dremio-intelligent-lakehouse-platform-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-scripts-api-openapi.yml
- filename: dremio-intelligent-lakehouse-platform-sources-api-openapi.yml
  format: yaml
  label: Dremio | Intelligent Lakehouse Platform Sources API
  slug: dremio-intelligent-lakehouse-platform-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/openapi/dremio-intelligent-lakehouse-platform-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dremio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dremio.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 12:46:55 2027 GMT
  host: www.dremio.com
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
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.dremio.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dremio | Intelligent Lakehouse Platform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dremio | Intelligent Lakehouse Platform, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dremio | Intelligent Lakehouse Platform
provider_slug: dremio-intelligent-lakehouse-platform
slug: dremio-intelligent-lakehouse-platform-domain-security
source_filename: dremio-intelligent-lakehouse-platform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dremio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:46:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dremio.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dremio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dremio.cloud\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dremio-intelligent-lakehouse-platform/security/dremio-intelligent-lakehouse-platform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data
- Analytics
- Lakehouse
- Apache Iceberg
- SQL
- Artificial Intelligence
---
