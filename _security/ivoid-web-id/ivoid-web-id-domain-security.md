---
api_specs:
- filename: ivoid-web-id-downloader-api-openapi.yml
  format: yaml
  label: Void API Downloader API
  slug: ivoid-web-id-downloader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-downloader-api-openapi.yml
- filename: ivoid-web-id-fun-api-openapi.yml
  format: yaml
  label: Void API Fun API
  slug: ivoid-web-id-fun-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-fun-api-openapi.yml
- filename: ivoid-web-id-games-api-openapi.yml
  format: yaml
  label: Void API Games API
  slug: ivoid-web-id-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-games-api-openapi.yml
- filename: ivoid-web-id-images-api-openapi.yml
  format: yaml
  label: Void API Images API
  slug: ivoid-web-id-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-images-api-openapi.yml
- filename: ivoid-web-id-maker-api-openapi.yml
  format: yaml
  label: Void API Maker API
  slug: ivoid-web-id-maker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-maker-api-openapi.yml
- filename: ivoid-web-id-search-tools-api-openapi.yml
  format: yaml
  label: Void API Search Tools API
  slug: ivoid-web-id-search-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-search-tools-api-openapi.yml
- filename: ivoid-web-id-stalk-api-openapi.yml
  format: yaml
  label: Void API Stalk API
  slug: ivoid-web-id-stalk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-stalk-api-openapi.yml
- filename: ivoid-web-id-tools-api-openapi.yml
  format: yaml
  label: Void API Tools API
  slug: ivoid-web-id-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-tools-api-openapi.yml
- filename: ivoid-web-id-ai-artificial-intelligence-api-openapi.yml
  format: yaml
  label: Void API AI (Artificial Intelligence) API
  slug: ivoid-web-id-ai-artificial-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-ai-artificial-intelligence-api-openapi.yml
- filename: ivoid-web-id-anime-reactions-api-openapi.yml
  format: yaml
  label: Void API Anime Reactions API
  slug: ivoid-web-id-anime-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivoid-web-id/openapi/ivoid-web-id-anime-reactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: web.id
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 09:54:52 2027 GMT
  host: ivoid.web.id
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Void API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Void API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Void API
provider_slug: ivoid-web-id
slug: ivoid-web-id-domain-security
source_filename: ivoid-web-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ivoid.web.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:54:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: web.id\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ivoid-web-id/security/ivoid-web-id-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Free
- REST
- Bots
- Application
---
