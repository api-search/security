---
api_specs:
- filename: igaming-tools-demand-api-openapi.yml
  format: yaml
  label: iGaming Tools Demand API
  slug: igaming-tools-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-demand-api-openapi.yml
- filename: igaming-tools-features-api-openapi.yml
  format: yaml
  label: iGaming Tools Features API
  slug: igaming-tools-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-features-api-openapi.yml
- filename: igaming-tools-jobs-api-openapi.yml
  format: yaml
  label: iGaming Tools Jobs API
  slug: igaming-tools-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-jobs-api-openapi.yml
- filename: igaming-tools-news-api-openapi.yml
  format: yaml
  label: iGaming Tools News API
  slug: igaming-tools-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-news-api-openapi.yml
- filename: igaming-tools-providers-api-openapi.yml
  format: yaml
  label: iGaming Tools Providers API
  slug: igaming-tools-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-providers-api-openapi.yml
- filename: igaming-tools-regulators-api-openapi.yml
  format: yaml
  label: iGaming Tools Regulators API
  slug: igaming-tools-regulators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-regulators-api-openapi.yml
- filename: igaming-tools-series-api-openapi.yml
  format: yaml
  label: iGaming Tools Series API
  slug: igaming-tools-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-series-api-openapi.yml
- filename: igaming-tools-slots-api-openapi.yml
  format: yaml
  label: iGaming Tools Slots API
  slug: igaming-tools-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-slots-api-openapi.yml
- filename: igaming-tools-sources-api-openapi.yml
  format: yaml
  label: iGaming Tools Sources API
  slug: igaming-tools-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-sources-api-openapi.yml
- filename: igaming-tools-stats-api-openapi.yml
  format: yaml
  label: iGaming Tools Stats API
  slug: igaming-tools-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-stats-api-openapi.yml
- filename: igaming-tools-themes-api-openapi.yml
  format: yaml
  label: iGaming Tools Themes API
  slug: igaming-tools-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igaming-tools/openapi/igaming-tools-themes-api-openapi.yml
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
  domain: i-gaming.tools
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 07:46:09 2027 GMT
  host: i-gaming.tools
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
- cert_expires: Feb  8 07:46:09 2027 GMT
  host: mcp.i-gaming.tools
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
name: iGaming Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iGaming Tools, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iGaming Tools
provider_slug: igaming-tools
slug: igaming-tools-domain-security
source_filename: igaming-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: i-gaming.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.i-gaming.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:46:09 2027 GMT\n  hsts: false\ndomains:\n- domain: i-gaming.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/igaming-tools/security/igaming-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- iGaming
- Online Casino
- Gambling
- slot games
- slot metadata
- gambling regulation
- Industry News
- Job
- market demand
- Analytics
- REST API
- OpenAPI
- MCP Server
- llms.txt
- LLM Tooling
- slot RTP
- paytable data
- search demand
- iGaming jobs
- agent-ready API
- read-only API
---
