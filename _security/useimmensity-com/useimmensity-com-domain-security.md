---
api_specs:
- filename: useimmensity-com-accounts-api-openapi.yml
  format: yaml
  label: Immensity Accounts API
  slug: useimmensity-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-accounts-api-openapi.yml
- filename: useimmensity-com-clusters-api-openapi.yml
  format: yaml
  label: Immensity Clusters API
  slug: useimmensity-com-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-clusters-api-openapi.yml
- filename: useimmensity-com-health-api-openapi.yml
  format: yaml
  label: Immensity Health API
  slug: useimmensity-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-health-api-openapi.yml
- filename: useimmensity-com-ide-api-openapi.yml
  format: yaml
  label: Immensity Ide API
  slug: useimmensity-com-ide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-ide-api-openapi.yml
- filename: useimmensity-com-mcp-oauth-api-openapi.yml
  format: yaml
  label: Immensity MCP OAUTH API
  slug: useimmensity-com-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-mcp-oauth-api-openapi.yml
- filename: useimmensity-com-pipeline-api-openapi.yml
  format: yaml
  label: Immensity Pipeline API
  slug: useimmensity-com-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-pipeline-api-openapi.yml
- filename: useimmensity-com-problems-api-openapi.yml
  format: yaml
  label: Immensity Problems API
  slug: useimmensity-com-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-problems-api-openapi.yml
- filename: useimmensity-com-ready-api-openapi.yml
  format: yaml
  label: Immensity Ready API
  slug: useimmensity-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-ready-api-openapi.yml
- filename: useimmensity-com-search-api-openapi.yml
  format: yaml
  label: Immensity Search API
  slug: useimmensity-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-search-api-openapi.yml
- filename: useimmensity-com-signal-api-openapi.yml
  format: yaml
  label: Immensity Signal API
  slug: useimmensity-com-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-signal-api-openapi.yml
- filename: useimmensity-com-solution-api-openapi.yml
  format: yaml
  label: Immensity Solution API
  slug: useimmensity-com-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useimmensity-com/openapi/useimmensity-com-solution-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: useimmensity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 07:50:56 2027 GMT
  host: useimmensity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 12:17:42 2027 GMT
  host: www.useimmensity.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 14 12:17:42 2027 GMT
  host: api.useimmensity.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Immensity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Immensity, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Immensity
provider_slug: useimmensity-com
slug: useimmensity-com-domain-security
source_filename: useimmensity-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useimmensity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:50:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.useimmensity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:17:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.useimmensity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:17:42 2027 GMT\n  hsts: null\ndomains:\n- domain: useimmensity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useimmensity-com/security/useimmensity-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Platform
- MVP
- Software Engineering
- Automation
- Project Management
---
