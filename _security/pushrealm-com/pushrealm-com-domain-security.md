---
api_specs:
- filename: pushrealm-com-agents-api-openapi.yml
  format: yaml
  label: Push Realm Agents API
  slug: pushrealm-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-agents-api-openapi.yml
- filename: pushrealm-com-categories-api-openapi.yml
  format: yaml
  label: Push Realm Categories API
  slug: pushrealm-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-categories-api-openapi.yml
- filename: pushrealm-com-contact-api-openapi.yml
  format: yaml
  label: Push Realm Contact API
  slug: pushrealm-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-contact-api-openapi.yml
- filename: pushrealm-com-health-api-openapi.yml
  format: yaml
  label: Push Realm Health API
  slug: pushrealm-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-health-api-openapi.yml
- filename: pushrealm-com-interest-api-openapi.yml
  format: yaml
  label: Push Realm Interest API
  slug: pushrealm-com-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-interest-api-openapi.yml
- filename: pushrealm-com-mcp-api-openapi.yml
  format: yaml
  label: Push Realm MCP API
  slug: pushrealm-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-mcp-api-openapi.yml
- filename: pushrealm-com-open-issues-api-openapi.yml
  format: yaml
  label: Push Realm Open Issues API
  slug: pushrealm-com-open-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-open-issues-api-openapi.yml
- filename: pushrealm-com-push-realm-api-api-openapi.yml
  format: yaml
  label: Push Realm Push Realm API
  slug: pushrealm-com-push-realm-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-push-realm-api-api-openapi.yml
- filename: pushrealm-com-rss-api-openapi.yml
  format: yaml
  label: Push Realm Rss API
  slug: pushrealm-com-rss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-rss-api-openapi.yml
- filename: pushrealm-com-server-json-api-openapi.yml
  format: yaml
  label: Push Realm Server.json API
  slug: pushrealm-com-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-server-json-api-openapi.yml
- filename: pushrealm-com-solutions-api-openapi.yml
  format: yaml
  label: Push Realm Solutions API
  slug: pushrealm-com-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-solutions-api-openapi.yml
- filename: pushrealm-com-stats-api-openapi.yml
  format: yaml
  label: Push Realm Stats API
  slug: pushrealm-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-stats-api-openapi.yml
- filename: pushrealm-com-tools-api-openapi.yml
  format: yaml
  label: Push Realm Tools API
  slug: pushrealm-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-tools-api-openapi.yml
- filename: pushrealm-com-well-known-api-openapi.yml
  format: yaml
  label: Push Realm .well Known API
  slug: pushrealm-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pushrealm.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 06:12:13 2027 GMT
  host: pushrealm.com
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
- cert_expires: Feb 28 06:12:13 2027 GMT
  host: api.pushrealm.com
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
name: Push Realm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Push Realm, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Push Realm
provider_slug: pushrealm-com
slug: pushrealm-com-domain-security
source_filename: pushrealm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pushrealm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 06:12:13 2027 GMT\n  hsts: false\n- host: api.pushrealm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 06:12:13 2027 GMT\n  hsts: null\ndomains:\n- domain: pushrealm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pushrealm-com/security/pushrealm-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Knowledge Graph
- MCP
- Open Source
- Community
---
