---
api_specs:
- filename: fabric-origin-entertainment-api-openapi.yml
  format: yaml
  label: Fabric Origin Entertainment API
  slug: entertainment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-entertainment-api-openapi.yml
- filename: fabric-origin-celebrity-api-openapi.yml
  format: yaml
  label: Fabric Origin Celebrity API
  slug: celebrity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-celebrity-api-openapi.yml
- filename: fabric-origin-videos-api-openapi.yml
  format: yaml
  label: Fabric Origin Video API
  slug: video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-videos-api-openapi.yml
- filename: fabric-origin-images-api-openapi.yml
  format: yaml
  label: Fabric Origin Image API
  slug: image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-images-api-openapi.yml
- filename: fabric-origin-entertainment-api-openapi.yml
  format: yaml
  label: Fabric Origin Entertainment API
  slug: fabric-origin-entertainment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-entertainment-api-openapi.yml
- filename: fabric-origin-images-api-openapi.yml
  format: yaml
  label: Fabric Origin Images API
  slug: fabric-origin-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-images-api-openapi.yml
- filename: fabric-origin-videos-api-openapi.yml
  format: yaml
  label: Fabric Origin Videos API
  slug: fabric-origin-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-videos-api-openapi.yml
- filename: fabric-origin-fandango-api-openapi.yml
  format: yaml
  label: Fabric Origin Fandango API
  slug: fandango-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-fandango-api-openapi.yml
- filename: fabric-origin-metacritic-api-openapi.yml
  format: yaml
  label: Fabric Origin Metacritic API
  slug: metacritic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-metacritic-api-openapi.yml
- filename: fabric-origin-analytics-api-openapi.yml
  format: yaml
  label: Fabric Origin Analytics API
  slug: fabric-origin-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-analytics-api-openapi.yml
- filename: fabric-origin-common-api-openapi.yml
  format: yaml
  label: Fabric Origin Common API
  slug: fabric-origin-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-common-api-openapi.yml
- filename: fabric-origin-commonsense-api-openapi.yml
  format: yaml
  label: Fabric Origin Commonsense API
  slug: fabric-origin-commonsense-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-commonsense-api-openapi.yml
- filename: fabric-origin-katchmedia-api-openapi.yml
  format: yaml
  label: Fabric Origin Katchmedia API
  slug: fabric-origin-katchmedia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-katchmedia-api-openapi.yml
- filename: fabric-origin-rabbitrecommendations-api-openapi.yml
  format: yaml
  label: Fabric Origin Rabbitrecommendations API
  slug: fabric-origin-rabbitrecommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-rabbitrecommendations-api-openapi.yml
- filename: fabric-origin-rev-api-openapi.yml
  format: yaml
  label: Fabric Origin Rev API
  slug: fabric-origin-rev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-rev-api-openapi.yml
- filename: fabric-origin-rottentomatoes-api-openapi.yml
  format: yaml
  label: Fabric Origin Rottentomatoes API
  slug: fabric-origin-rottentomatoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-rottentomatoes-api-openapi.yml
- filename: fabric-origin-tvgrid-api-openapi.yml
  format: yaml
  label: Fabric Origin Tvgrid API
  slug: fabric-origin-tvgrid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-origin/openapi/fabric-origin-tvgrid-api-openapi.yml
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
  domain: fabricdata.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: www.fabricdata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 01:09:06 2027 GMT
  host: knowledgebase.fabricdata.com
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
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.origin.fabricdata.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Fabric Origin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fabric Origin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fabric Origin
provider_slug: fabric-origin
slug: fabric-origin-domain-security
source_filename: fabric-origin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fabricdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: knowledgebase.fabricdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:09:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.origin.fabricdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fabricdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fabric-origin/security/fabric-origin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Entertainment
- Metadata
- Movies
- Television
- Games
- Celebrities
- Trailers
- Image
- TV Listings
- Market Intelligence
- Media
- MCP
---
