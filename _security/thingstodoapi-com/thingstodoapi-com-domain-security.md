---
api_specs:
- filename: thingstodoapi-com-coverage-api-openapi.yml
  format: yaml
  label: thingstodoapi-com Coverage API
  slug: thingstodoapi-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingstodoapi-com/openapi/thingstodoapi-com-coverage-api-openapi.yml
- filename: thingstodoapi-com-events-api-openapi.yml
  format: yaml
  label: thingstodoapi-com Events API
  slug: thingstodoapi-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingstodoapi-com/openapi/thingstodoapi-com-events-api-openapi.yml
- filename: thingstodoapi-com-keys-api-openapi.yml
  format: yaml
  label: thingstodoapi-com Keys API
  slug: thingstodoapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingstodoapi-com/openapi/thingstodoapi-com-keys-api-openapi.yml
- filename: thingstodoapi-com-mcp-api-openapi.yml
  format: yaml
  label: thingstodoapi-com MCP API
  slug: thingstodoapi-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingstodoapi-com/openapi/thingstodoapi-com-mcp-api-openapi.yml
- filename: thingstodoapi-com-search-api-openapi.yml
  format: yaml
  label: thingstodoapi-com Search API
  slug: thingstodoapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingstodoapi-com/openapi/thingstodoapi-com-search-api-openapi.yml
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
  domain: thingstodoapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 20:32:39 2027 GMT
  host: thingstodoapi.com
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
- cert_expires: Feb 10 20:32:39 2027 GMT
  host: api.thingstodoapi.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: thingstodoapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for thingstodoapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: thingstodoapi-com
provider_slug: thingstodoapi-com
slug: thingstodoapi-com-domain-security
source_filename: thingstodoapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thingstodoapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:32:39 2027 GMT\n  hsts: false\n- host: api.thingstodoapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:32:39 2027 GMT\n  hsts: false\ndomains:\n- domain: thingstodoapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thingstodoapi-com/security/thingstodoapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Event
- Local
- Artificial Intelligence
- JSON
- MCP
---
