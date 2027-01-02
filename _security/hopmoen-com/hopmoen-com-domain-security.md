---
api_specs:
- filename: hopmoen-com-analytics-api-openapi.yml
  format: yaml
  label: Hopmoen Analytics API
  slug: hopmoen-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-analytics-api-openapi.yml
- filename: hopmoen-com-auth-api-openapi.yml
  format: yaml
  label: Hopmoen Auth API
  slug: hopmoen-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-auth-api-openapi.yml
- filename: hopmoen-com-brand-api-openapi.yml
  format: yaml
  label: Hopmoen Brand API
  slug: hopmoen-com-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-brand-api-openapi.yml
- filename: hopmoen-com-facets-api-openapi.yml
  format: yaml
  label: Hopmoen Facets API
  slug: hopmoen-com-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-facets-api-openapi.yml
- filename: hopmoen-com-favicon-ico-api-openapi.yml
  format: yaml
  label: Hopmoen Favicon.ico API
  slug: hopmoen-com-favicon-ico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-favicon-ico-api-openapi.yml
- filename: hopmoen-com-filters-api-openapi.yml
  format: yaml
  label: Hopmoen Filters API
  slug: hopmoen-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-filters-api-openapi.yml
- filename: hopmoen-com-health-api-openapi.yml
  format: yaml
  label: Hopmoen Health API
  slug: hopmoen-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-health-api-openapi.yml
- filename: hopmoen-com-hopmoen-api-openapi.yml
  format: yaml
  label: Hopmoen Hopmoen API
  slug: hopmoen-com-hopmoen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-hopmoen-api-openapi.yml
- filename: hopmoen-com-keys-api-openapi.yml
  format: yaml
  label: Hopmoen Keys API
  slug: hopmoen-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-keys-api-openapi.yml
- filename: hopmoen-com-mcp-api-openapi.yml
  format: yaml
  label: Hopmoen MCP API
  slug: hopmoen-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-mcp-api-openapi.yml
- filename: hopmoen-com-me-api-openapi.yml
  format: yaml
  label: Hopmoen Me API
  slug: hopmoen-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-me-api-openapi.yml
- filename: hopmoen-com-openapi-json-api-openapi.yml
  format: yaml
  label: Hopmoen Openapi.json API
  slug: hopmoen-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-openapi-json-api-openapi.yml
- filename: hopmoen-com-privacy-api-openapi.yml
  format: yaml
  label: Hopmoen Privacy API
  slug: hopmoen-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-privacy-api-openapi.yml
- filename: hopmoen-com-providers-api-openapi.yml
  format: yaml
  label: Hopmoen Providers API
  slug: hopmoen-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-providers-api-openapi.yml
- filename: hopmoen-com-stats-api-openapi.yml
  format: yaml
  label: Hopmoen Stats API
  slug: hopmoen-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-stats-api-openapi.yml
- filename: hopmoen-com-well-known-api-openapi.yml
  format: yaml
  label: Hopmoen .well Known API
  slug: hopmoen-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-well-known-api-openapi.yml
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
  domain: hopmoen.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 06:08:28 2027 GMT
  host: hopmoen.com
  hsts: false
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
- cert_expires: Mar  6 06:07:32 2027 GMT
  host: docs.hopmoen.com
  hsts: false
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
- cert_expires: Mar  6 06:08:28 2027 GMT
  host: app.hopmoen.com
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
name: Hopmoen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hopmoen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hopmoen
provider_slug: hopmoen-com
slug: hopmoen-com-domain-security
source_filename: hopmoen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hopmoen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:08:28 2027 GMT\n  hsts: false\n- host: docs.hopmoen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:07:32 2027 GMT\n  hsts: false\n- host: app.hopmoen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:08:28 2027 GMT\n  hsts: null\ndomains:\n- domain: hopmoen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hopmoen-com/security/hopmoen-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Data
- MCP
---
