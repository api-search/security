---
api_specs:
- filename: audioscrape-com-account-api-openapi.yml
  format: yaml
  label: Audioscrape Account API
  slug: audioscrape-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-account-api-openapi.yml
- filename: audioscrape-com-agent-rail-api-openapi.yml
  format: yaml
  label: Audioscrape Agent rail API
  slug: audioscrape-com-agent-rail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-agent-rail-api-openapi.yml
- filename: audioscrape-com-api-keys-api-openapi.yml
  format: yaml
  label: Audioscrape API Keys API
  slug: audioscrape-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-api-keys-api-openapi.yml
- filename: audioscrape-com-charts-api-openapi.yml
  format: yaml
  label: Audioscrape Charts API
  slug: audioscrape-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-charts-api-openapi.yml
- filename: audioscrape-com-data-export-api-openapi.yml
  format: yaml
  label: Audioscrape Data Export API
  slug: audioscrape-com-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-data-export-api-openapi.yml
- filename: audioscrape-com-episodes-api-openapi.yml
  format: yaml
  label: Audioscrape Episodes API
  slug: audioscrape-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-episodes-api-openapi.yml
- filename: audioscrape-com-items-api-openapi.yml
  format: yaml
  label: Audioscrape Items API
  slug: audioscrape-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-items-api-openapi.yml
- filename: audioscrape-com-knowledge-graph-api-openapi.yml
  format: yaml
  label: Audioscrape Knowledge Graph API
  slug: audioscrape-com-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-knowledge-graph-api-openapi.yml
- filename: audioscrape-com-libraries-api-openapi.yml
  format: yaml
  label: Audioscrape Libraries API
  slug: audioscrape-com-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-libraries-api-openapi.yml
- filename: audioscrape-com-persons-api-openapi.yml
  format: yaml
  label: Audioscrape Persons API
  slug: audioscrape-com-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-persons-api-openapi.yml
- filename: audioscrape-com-podcasts-api-openapi.yml
  format: yaml
  label: Audioscrape Podcasts API
  slug: audioscrape-com-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-podcasts-api-openapi.yml
- filename: audioscrape-com-search-api-openapi.yml
  format: yaml
  label: Audioscrape Search API
  slug: audioscrape-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-search-api-openapi.yml
- filename: audioscrape-com-system-api-openapi.yml
  format: yaml
  label: Audioscrape System API
  slug: audioscrape-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-system-api-openapi.yml
- filename: audioscrape-com-workspaces-api-openapi.yml
  format: yaml
  label: Audioscrape Workspaces API
  slug: audioscrape-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-workspaces-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audioscrape.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 14:28:06 2027 GMT
  host: audioscrape.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 22:21:47 2027 GMT
  host: www.audioscrape.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Audioscrape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audioscrape, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Audioscrape
provider_slug: audioscrape-com
slug: audioscrape-com-domain-security
source_filename: audioscrape-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audioscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:28:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.audioscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:21:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: audioscrape.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audioscrape-com/security/audioscrape-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Audio
- Artificial Intelligence
- Transcription
- Search
- MCP
---
