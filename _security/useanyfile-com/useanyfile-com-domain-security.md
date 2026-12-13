---
api_specs:
- filename: useanyfile-com-analytics-api-openapi.yml
  format: yaml
  label: AnyFile Analytics API
  slug: useanyfile-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-analytics-api-openapi.yml
- filename: useanyfile-com-anyfile-rest-api-api-openapi.yml
  format: yaml
  label: AnyFile AnyFile REST API
  slug: useanyfile-com-anyfile-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-anyfile-rest-api-api-openapi.yml
- filename: useanyfile-com-files-api-openapi.yml
  format: yaml
  label: AnyFile Files API
  slug: useanyfile-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-files-api-openapi.yml
- filename: useanyfile-com-folders-api-openapi.yml
  format: yaml
  label: AnyFile Folders API
  slug: useanyfile-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-folders-api-openapi.yml
- filename: useanyfile-com-requests-api-openapi.yml
  format: yaml
  label: AnyFile Requests API
  slug: useanyfile-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-requests-api-openapi.yml
- filename: useanyfile-com-shares-api-openapi.yml
  format: yaml
  label: AnyFile Shares API
  slug: useanyfile-com-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-shares-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: useanyfile.com
  spf: true
hosts:
- cert_expires: Jan  7 21:08:01 2027 GMT
  host: useanyfile.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AnyFile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AnyFile, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AnyFile
provider_slug: useanyfile-com
slug: useanyfile-com-domain-security
source_filename: useanyfile-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useanyfile.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 21:08:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useanyfile.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useanyfile-com/security/useanyfile-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Sharing
- Cloud Storage
- MCP
- Software-as-a-Service
---
