---
api_specs:
- filename: swaggerhub-domains-api-openapi.yml
  format: yaml
  label: SwaggerHub Domains API
  slug: swaggerhub-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-domains-api-openapi.yml
- filename: swaggerhub-integrations-api-openapi.yml
  format: yaml
  label: SwaggerHub Integrations API
  slug: swaggerhub-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-integrations-api-openapi.yml
- filename: swaggerhub-organizations-api-openapi.yml
  format: yaml
  label: SwaggerHub Organizations API
  slug: swaggerhub-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-organizations-api-openapi.yml
- filename: swaggerhub-projects-api-openapi.yml
  format: yaml
  label: SwaggerHub Projects API
  slug: swaggerhub-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-projects-api-openapi.yml
- filename: swaggerhub-search-api-openapi.yml
  format: yaml
  label: SwaggerHub Search API
  slug: swaggerhub-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-search-api-openapi.yml
- filename: swaggerhub-settings-api-openapi.yml
  format: yaml
  label: SwaggerHub Settings API
  slug: swaggerhub-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-settings-api-openapi.yml
- filename: swaggerhub-standardization-api-openapi.yml
  format: yaml
  label: SwaggerHub Standardization API
  slug: swaggerhub-standardization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-standardization-api-openapi.yml
- filename: swaggerhub-teams-api-openapi.yml
  format: yaml
  label: SwaggerHub Teams API
  slug: swaggerhub-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-teams-api-openapi.yml
- filename: swaggerhub-apis-api-openapi.yml
  format: yaml
  label: SwaggerHub APIs API
  slug: swaggerhub-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-apis-api-openapi.yml
- filename: swaggerhub-templates-api-openapi.yml
  format: yaml
  label: SwaggerHub Templates API
  slug: swaggerhub-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-templates-api-openapi.yml
- filename: swaggerhub-api-references-api-openapi.yml
  format: yaml
  label: SwaggerHub API References API
  slug: swaggerhub-api-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-api-references-api-openapi.yml
- filename: swaggerhub-notifications-api-openapi.yml
  format: yaml
  label: SwaggerHub Notifications API
  slug: swaggerhub-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-notifications-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: swagger.io
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: smartbear.com
  spf: true
hosts:
- cert_expires: Jan 31 03:00:16 2027 GMT
  host: swagger.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 30 17:09:30 2027 GMT
  host: support.smartbear.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.swaggerhub.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SwaggerHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SwaggerHub, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SwaggerHub
provider_slug: swaggerhub
slug: swaggerhub-domain-security
source_filename: swaggerhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swagger.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 03:00:16 2027 GMT\n  hsts: false\n- host: support.smartbear.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:09:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.swaggerhub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: swagger.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: smartbear.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swaggerhub/security/swaggerhub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Design
- API Management
- API Registry
- Developer Tools
- Documentation
- OpenAPI
- SmartBear
---
