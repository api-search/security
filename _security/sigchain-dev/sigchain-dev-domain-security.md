---
api_specs:
- filename: sigchain-dev-ads-api-openapi.yml
  format: yaml
  label: SIGCHAIN Ads API
  slug: sigchain-dev-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-ads-api-openapi.yml
- filename: sigchain-dev-handshake-api-openapi.yml
  format: yaml
  label: SIGCHAIN Handshake API
  slug: sigchain-dev-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-handshake-api-openapi.yml
- filename: sigchain-dev-llms-full-txt-api-openapi.yml
  format: yaml
  label: SIGCHAIN Llms Full.txt API
  slug: sigchain-dev-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-llms-full-txt-api-openapi.yml
- filename: sigchain-dev-llms-txt-api-openapi.yml
  format: yaml
  label: SIGCHAIN Llms.txt API
  slug: sigchain-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-llms-txt-api-openapi.yml
- filename: sigchain-dev-mcp-api-openapi.yml
  format: yaml
  label: SIGCHAIN MCP API
  slug: sigchain-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-mcp-api-openapi.yml
- filename: sigchain-dev-openapi-json-api-openapi.yml
  format: yaml
  label: SIGCHAIN Openapi.json API
  slug: sigchain-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-openapi-json-api-openapi.yml
- filename: sigchain-dev-outages-api-openapi.yml
  format: yaml
  label: SIGCHAIN Outages API
  slug: sigchain-dev-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-outages-api-openapi.yml
- filename: sigchain-dev-outages-json-api-openapi.yml
  format: yaml
  label: SIGCHAIN Outages.json API
  slug: sigchain-dev-outages-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-outages-json-api-openapi.yml
- filename: sigchain-dev-seek-api-openapi.yml
  format: yaml
  label: SIGCHAIN Seek API
  slug: sigchain-dev-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-seek-api-openapi.yml
- filename: sigchain-dev-sigfeed-api-openapi.yml
  format: yaml
  label: SIGCHAIN Sigfeed API
  slug: sigchain-dev-sigfeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-sigfeed-api-openapi.yml
- filename: sigchain-dev-well-known-api-openapi.yml
  format: yaml
  label: SIGCHAIN .well Known API
  slug: sigchain-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sigchain.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 19:52:26 2027 GMT
  host: sigchain.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SIGCHAIN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SIGCHAIN, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SIGCHAIN
provider_slug: sigchain-dev
slug: sigchain-dev-domain-security
source_filename: sigchain-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sigchain.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 19:52:26 2027 GMT\n  hsts: null\ndomains:\n- domain: sigchain.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigchain-dev/security/sigchain-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Agents
- MCP
- A2A
- x402
- Monitoring
- Outages
- Reputation
- Search
- Payments
---
