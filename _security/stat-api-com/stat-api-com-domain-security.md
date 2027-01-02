---
api_specs:
- filename: stat-api-com-dfs-api-openapi.yml
  format: yaml
  label: stat-api-com DFS API
  slug: stat-api-com-dfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-dfs-api-openapi.yml
- filename: stat-api-com-mlb-api-openapi.yml
  format: yaml
  label: stat-api-com MLB API
  slug: stat-api-com-mlb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-mlb-api-openapi.yml
- filename: stat-api-com-nba-api-openapi.yml
  format: yaml
  label: stat-api-com NBA API
  slug: stat-api-com-nba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nba-api-openapi.yml
- filename: stat-api-com-nfl-api-openapi.yml
  format: yaml
  label: stat-api-com NFL API
  slug: stat-api-com-nfl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nfl-api-openapi.yml
- filename: stat-api-com-nhl-api-openapi.yml
  format: yaml
  label: stat-api-com NHL API
  slug: stat-api-com-nhl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nhl-api-openapi.yml
- filename: stat-api-com-pga-api-openapi.yml
  format: yaml
  label: stat-api-com PGA API
  slug: stat-api-com-pga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-pga-api-openapi.yml
- filename: stat-api-com-reference-api-openapi.yml
  format: yaml
  label: stat-api-com Reference API
  slug: stat-api-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-reference-api-openapi.yml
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
  domain: stat-api.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 17:48:43 2027 GMT
  host: stat-api.com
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
- cert_expires: Feb  8 21:09:27 2027 GMT
  host: api.stat-api.com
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
name: stat-api-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for stat-api-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: stat-api-com
provider_slug: stat-api-com
slug: stat-api-com-domain-security
source_filename: stat-api-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stat-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:48:43 2027 GMT\n  hsts: false\n- host: api.stat-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:09:27 2027 GMT\n  hsts: null\ndomains:\n- domain: stat-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stat-api-com/security/stat-api-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Data
- DFS
- Fantasy
---
