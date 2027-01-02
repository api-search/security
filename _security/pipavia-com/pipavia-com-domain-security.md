---
api_specs:
- filename: pipavia-com-account-api-openapi.yml
  format: yaml
  label: Pipavia Account API
  slug: pipavia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-account-api-openapi.yml
- filename: pipavia-com-admin-api-openapi.yml
  format: yaml
  label: Pipavia Admin API
  slug: pipavia-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-admin-api-openapi.yml
- filename: pipavia-com-audit-api-openapi.yml
  format: yaml
  label: Pipavia Audit API
  slug: pipavia-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-audit-api-openapi.yml
- filename: pipavia-com-billing-api-openapi.yml
  format: yaml
  label: Pipavia Billing API
  slug: pipavia-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-billing-api-openapi.yml
- filename: pipavia-com-byok-api-openapi.yml
  format: yaml
  label: Pipavia Byok API
  slug: pipavia-com-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-byok-api-openapi.yml
- filename: pipavia-com-catalog-api-openapi.yml
  format: yaml
  label: Pipavia Catalog API
  slug: pipavia-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-catalog-api-openapi.yml
- filename: pipavia-com-credits-api-openapi.yml
  format: yaml
  label: Pipavia Credits API
  slug: pipavia-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-credits-api-openapi.yml
- filename: pipavia-com-discovery-api-openapi.yml
  format: yaml
  label: Pipavia Discovery API
  slug: pipavia-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-discovery-api-openapi.yml
- filename: pipavia-com-endpoints-api-openapi.yml
  format: yaml
  label: Pipavia Endpoints API
  slug: pipavia-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-endpoints-api-openapi.yml
- filename: pipavia-com-human-api-openapi.yml
  format: yaml
  label: Pipavia Human API
  slug: pipavia-com-human-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-human-api-openapi.yml
- filename: pipavia-com-keys-api-openapi.yml
  format: yaml
  label: Pipavia Keys API
  slug: pipavia-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-keys-api-openapi.yml
- filename: pipavia-com-mcp-api-openapi.yml
  format: yaml
  label: Pipavia MCP API
  slug: pipavia-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-mcp-api-openapi.yml
- filename: pipavia-com-meta-api-openapi.yml
  format: yaml
  label: Pipavia Meta API
  slug: pipavia-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-meta-api-openapi.yml
- filename: pipavia-com-routing-api-openapi.yml
  format: yaml
  label: Pipavia Routing API
  slug: pipavia-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-routing-api-openapi.yml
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
  domain: pipavia.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 12:42:06 2027 GMT
  host: pipavia.com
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
- cert_expires: Feb  9 06:46:36 2027 GMT
  host: router.pipavia.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pipavia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipavia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pipavia
provider_slug: pipavia-com
slug: pipavia-com-domain-security
source_filename: pipavia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipavia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 12:42:06 2027 GMT\n  hsts: false\n- host: router.pipavia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:46:36 2027 GMT\n  hsts: null\ndomains:\n- domain: pipavia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipavia-com/security/pipavia-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Data
- MCP
- Connectors
---
