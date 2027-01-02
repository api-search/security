---
api_specs:
- filename: originwall-io-ask-api-openapi.yml
  format: yaml
  label: Origin Wall Ask API
  slug: originwall-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-ask-api-openapi.yml
- filename: originwall-io-card-api-openapi.yml
  format: yaml
  label: Origin Wall Card API
  slug: originwall-io-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-card-api-openapi.yml
- filename: originwall-io-cards-api-openapi.yml
  format: yaml
  label: Origin Wall Cards API
  slug: originwall-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-cards-api-openapi.yml
- filename: originwall-io-events-api-openapi.yml
  format: yaml
  label: Origin Wall Events API
  slug: originwall-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-events-api-openapi.yml
- filename: originwall-io-feed-api-openapi.yml
  format: yaml
  label: Origin Wall Feed API
  slug: originwall-io-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-feed-api-openapi.yml
- filename: originwall-io-mcp-api-openapi.yml
  format: yaml
  label: Origin Wall MCP API
  slug: originwall-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: originwall.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 00:27:41 2027 GMT
  host: originwall.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Origin Wall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Origin Wall, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Origin Wall
provider_slug: originwall-io
slug: originwall-io-domain-security
source_filename: originwall-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: originwall.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:27:41 2027 GMT\n  hsts: false\ndomains:\n- domain: originwall.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/originwall-io/security/originwall-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Product Launches
- Startups
- MCP
- Open Data
- Datasets
---
