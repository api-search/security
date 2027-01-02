---
api_specs:
- filename: trendswap-app-account-credits-api-openapi.yml
  format: yaml
  label: TrendSwap Account & Credits API
  slug: trendswap-app-account-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-account-credits-api-openapi.yml
- filename: trendswap-app-media-portraits-api-openapi.yml
  format: yaml
  label: TrendSwap Media & Portraits API
  slug: trendswap-app-media-portraits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-media-portraits-api-openapi.yml
- filename: trendswap-app-model-context-protocol-mcp-api-openapi.yml
  format: yaml
  label: TrendSwap Model Context Protocol (MCP) API
  slug: trendswap-app-model-context-protocol-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-model-context-protocol-mcp-api-openapi.yml
- filename: trendswap-app-system-api-openapi.yml
  format: yaml
  label: TrendSwap System API
  slug: trendswap-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-system-api-openapi.yml
- filename: trendswap-app-templates-api-openapi.yml
  format: yaml
  label: TrendSwap Templates API
  slug: trendswap-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-templates-api-openapi.yml
- filename: trendswap-app-video-generation-api-openapi.yml
  format: yaml
  label: TrendSwap Video Generation API
  slug: trendswap-app-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-video-generation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: trendswap.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 08:02:10 2027 GMT
  host: trendswap.app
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
name: TrendSwap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrendSwap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TrendSwap
provider_slug: trendswap-app
slug: trendswap-app-domain-security
source_filename: trendswap-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trendswap.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:02:10 2027 GMT\n  hsts: false\ndomains:\n- domain: trendswap.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trendswap-app/security/trendswap-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Meme
- Templates
---
