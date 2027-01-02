---
api_specs:
- filename: dockflow-com-documents-api-openapi.yml
  format: yaml
  label: Dockflow Documents API
  slug: dockflow-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-documents-api-openapi.yml
- filename: dockflow-com-tradeflows-api-openapi.yml
  format: yaml
  label: Dockflow Tradeflows API
  slug: dockflow-com-tradeflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-tradeflows-api-openapi.yml
- filename: dockflow-com-upstream-api-openapi.yml
  format: yaml
  label: Dockflow Upstream API
  slug: dockflow-com-upstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-upstream-api-openapi.yml
- filename: dockflow-com-widget-api-openapi.yml
  format: yaml
  label: Dockflow Widget API
  slug: dockflow-com-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-widget-api-openapi.yml
- filename: dockflow-com-authorize-api-openapi.yml
  format: yaml
  label: Dockflow Authorize API
  slug: dockflow-com-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-authorize-api-openapi.yml
- filename: dockflow-com-callback-api-openapi.yml
  format: yaml
  label: Dockflow Callback API
  slug: dockflow-com-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-callback-api-openapi.yml
- filename: dockflow-com-device-auth-api-openapi.yml
  format: yaml
  label: Dockflow Device Auth API
  slug: dockflow-com-device-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-device-auth-api-openapi.yml
- filename: dockflow-com-dockflow-mcp-proxy-api-openapi.yml
  format: yaml
  label: Dockflow Dockflow MCP Proxy API
  slug: dockflow-com-dockflow-mcp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-dockflow-mcp-proxy-api-openapi.yml
- filename: dockflow-com-health-api-openapi.yml
  format: yaml
  label: Dockflow Health API
  slug: dockflow-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-health-api-openapi.yml
- filename: dockflow-com-logout-api-openapi.yml
  format: yaml
  label: Dockflow Logout API
  slug: dockflow-com-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-logout-api-openapi.yml
- filename: dockflow-com-public-api-openapi.yml
  format: yaml
  label: Dockflow Public API
  slug: dockflow-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-public-api-openapi.yml
- filename: dockflow-com-register-api-openapi.yml
  format: yaml
  label: Dockflow Register API
  slug: dockflow-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-register-api-openapi.yml
- filename: dockflow-com-token-api-openapi.yml
  format: yaml
  label: Dockflow Token API
  slug: dockflow-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-token-api-openapi.yml
- filename: dockflow-com-well-known-api-openapi.yml
  format: yaml
  label: Dockflow .well Known API
  slug: dockflow-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dockflow.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 16:35:56 2027 GMT
  host: dockflow.com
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
- cert_expires: Feb 17 19:33:24 2027 GMT
  host: docs.dockflow.com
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
- cert_expires: Feb 26 06:58:38 2027 GMT
  host: api.dockflow.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dockflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dockflow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dockflow
provider_slug: dockflow-com
slug: dockflow-com-domain-security
source_filename: dockflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dockflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:35:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dockflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:33:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dockflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:58:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dockflow.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dockflow-com/security/dockflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Shipping
- Logistics
- Container Tracking
- Freight Forwarding
- Supply Chain
---
