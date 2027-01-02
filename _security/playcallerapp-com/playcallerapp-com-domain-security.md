---
api_specs:
- filename: playcallerapp-com-account-api-openapi.yml
  format: yaml
  label: PlayCaller Account API
  slug: playcallerapp-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-account-api-openapi.yml
- filename: playcallerapp-com-cfb-api-openapi.yml
  format: yaml
  label: PlayCaller CFB API
  slug: playcallerapp-com-cfb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-cfb-api-openapi.yml
- filename: playcallerapp-com-f1-api-openapi.yml
  format: yaml
  label: PlayCaller F1 API
  slug: playcallerapp-com-f1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-f1-api-openapi.yml
- filename: playcallerapp-com-golf-api-openapi.yml
  format: yaml
  label: PlayCaller Golf API
  slug: playcallerapp-com-golf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-golf-api-openapi.yml
- filename: playcallerapp-com-intelligence-api-openapi.yml
  format: yaml
  label: PlayCaller Intelligence API
  slug: playcallerapp-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-intelligence-api-openapi.yml
- filename: playcallerapp-com-mcp-api-openapi.yml
  format: yaml
  label: PlayCaller MCP API
  slug: playcallerapp-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-mcp-api-openapi.yml
- filename: playcallerapp-com-mlb-api-openapi.yml
  format: yaml
  label: PlayCaller MLB API
  slug: playcallerapp-com-mlb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-mlb-api-openapi.yml
- filename: playcallerapp-com-multi-api-openapi.yml
  format: yaml
  label: PlayCaller Multi API
  slug: playcallerapp-com-multi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-multi-api-openapi.yml
- filename: playcallerapp-com-nascar-api-openapi.yml
  format: yaml
  label: PlayCaller NASCAR API
  slug: playcallerapp-com-nascar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-nascar-api-openapi.yml
- filename: playcallerapp-com-nba-api-openapi.yml
  format: yaml
  label: PlayCaller NBA API
  slug: playcallerapp-com-nba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-nba-api-openapi.yml
- filename: playcallerapp-com-nfl-api-openapi.yml
  format: yaml
  label: PlayCaller NFL API
  slug: playcallerapp-com-nfl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-nfl-api-openapi.yml
- filename: playcallerapp-com-nhl-api-openapi.yml
  format: yaml
  label: PlayCaller NHL API
  slug: playcallerapp-com-nhl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-nhl-api-openapi.yml
- filename: playcallerapp-com-soccer-api-openapi.yml
  format: yaml
  label: PlayCaller Soccer API
  slug: playcallerapp-com-soccer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-soccer-api-openapi.yml
- filename: playcallerapp-com-tennis-api-openapi.yml
  format: yaml
  label: PlayCaller Tennis API
  slug: playcallerapp-com-tennis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-tennis-api-openapi.yml
- filename: playcallerapp-com-ufc-api-openapi.yml
  format: yaml
  label: PlayCaller UFC API
  slug: playcallerapp-com-ufc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcallerapp-com/openapi/playcallerapp-com-ufc-api-openapi.yml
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
  domain: playcallerapp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 02:46:54 2027 GMT
  host: playcallerapp.com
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
- cert_expires: Feb  4 02:47:33 2027 GMT
  host: api.playcallerapp.com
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
name: PlayCaller Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlayCaller, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PlayCaller
provider_slug: playcallerapp-com
slug: playcallerapp-com-domain-security
source_filename: playcallerapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playcallerapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 02:46:54 2027 GMT\n  hsts: null\n- host: api.playcallerapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 02:47:33 2027 GMT\n  hsts: null\ndomains:\n- domain: playcallerapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playcallerapp-com/security/playcallerapp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Fantasy
- Data
- Artificial Intelligence
---
