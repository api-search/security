---
api_specs:
- filename: vakantio-de-auth-api-openapi.yml
  format: yaml
  label: Vakantio Auth API
  slug: vakantio-de-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-auth-api-openapi.yml
- filename: vakantio-de-blog-api-openapi.yml
  format: yaml
  label: Vakantio Blog API
  slug: vakantio-de-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-blog-api-openapi.yml
- filename: vakantio-de-destination-api-openapi.yml
  format: yaml
  label: Vakantio Destination API
  slug: vakantio-de-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destination-api-openapi.yml
- filename: vakantio-de-destinations-api-openapi.yml
  format: yaml
  label: Vakantio Destinations API
  slug: vakantio-de-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destinations-api-openapi.yml
- filename: vakantio-de-like-post-api-openapi.yml
  format: yaml
  label: Vakantio Like Post API
  slug: vakantio-de-like-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-like-post-api-openapi.yml
- filename: vakantio-de-mcp-api-openapi.yml
  format: yaml
  label: Vakantio MCP API
  slug: vakantio-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-mcp-api-openapi.yml
- filename: vakantio-de-posts-api-openapi.yml
  format: yaml
  label: Vakantio Posts API
  slug: vakantio-de-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-posts-api-openapi.yml
- filename: vakantio-de-search-api-openapi.yml
  format: yaml
  label: Vakantio Search API
  slug: vakantio-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-search-api-openapi.yml
- filename: vakantio-de-user-api-openapi.yml
  format: yaml
  label: Vakantio User API
  slug: vakantio-de-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-user-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vakantio.de
  spf: true
hosts:
- cert_expires: Jan  2 15:00:04 2027 GMT
  host: vakantio.de
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vakantio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vakantio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vakantio
provider_slug: vakantio-de
slug: vakantio-de-domain-security
source_filename: vakantio-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vakantio.de\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  2 15:00:04 2027 GMT\n  hsts: false\ndomains:\n- domain: vakantio.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vakantio-de/security/vakantio-de-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
---
