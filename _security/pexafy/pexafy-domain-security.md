---
api_specs:
- filename: pexafy-collections-api-openapi.yml
  format: yaml
  label: Pexafy Collections API
  slug: pexafy-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-collections-api-openapi.yml
- filename: pexafy-facets-api-openapi.yml
  format: yaml
  label: Pexafy Facets API
  slug: pexafy-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-facets-api-openapi.yml
- filename: pexafy-photos-api-openapi.yml
  format: yaml
  label: Pexafy Photos API
  slug: pexafy-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-photos-api-openapi.yml
- filename: pexafy-search-api-openapi.yml
  format: yaml
  label: Pexafy Search API
  slug: pexafy-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-search-api-openapi.yml
- filename: pexafy-usage-api-openapi.yml
  format: yaml
  label: Pexafy Usage API
  slug: pexafy-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: pexafy.com
  spf: true
hosts:
- cert_expires: Feb  3 11:34:23 2027 GMT
  host: www.pexafy.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 11:34:23 2027 GMT
  host: docs.pexafy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 11:34:23 2027 GMT
  host: api.pexafy.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pexafy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pexafy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pexafy
provider_slug: pexafy
slug: pexafy-domain-security
source_filename: pexafy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pexafy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:34:23 2027 GMT\n  hsts: null\n- host: docs.pexafy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:34:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pexafy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:34:23 2027 GMT\n  hsts: null\ndomains:\n- domain: pexafy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pexafy/security/pexafy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Image
- Photos
- Stock Photos
- Image Search
- Semantic Search
- Computer Vision
- Embeddings
- MCP
- Agent-Native
- Content Licensing
---
