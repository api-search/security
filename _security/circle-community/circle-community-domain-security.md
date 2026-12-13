---
api_specs:
- filename: circle-community-asyncapi.yml
  format: yaml
  label: Circle Realtime WebSocket API
  slug: circle-community-realtime-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/circle-community/asyncapi/circle-community-asyncapi.yml
- filename: circle-community-admin-courses-api-openapi.yml
  format: yaml
  label: Circle Admin - Courses API
  slug: circle-community-admin-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-admin-courses-api-openapi.yml
- filename: circle-community-admin-events-api-openapi.yml
  format: yaml
  label: Circle Admin - Events API
  slug: circle-community-admin-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-admin-events-api-openapi.yml
- filename: circle-community-admin-members-api-openapi.yml
  format: yaml
  label: Circle Admin - Members API
  slug: circle-community-admin-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-admin-members-api-openapi.yml
- filename: circle-community-admin-posts-api-openapi.yml
  format: yaml
  label: Circle Admin - Posts API
  slug: circle-community-admin-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-admin-posts-api-openapi.yml
- filename: circle-community-admin-spaces-api-openapi.yml
  format: yaml
  label: Circle Admin - Spaces API
  slug: circle-community-admin-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-admin-spaces-api-openapi.yml
- filename: circle-community-headless-auth-api-openapi.yml
  format: yaml
  label: Circle Headless - Auth API
  slug: circle-community-headless-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-headless-auth-api-openapi.yml
- filename: circle-community-headless-member-api-openapi.yml
  format: yaml
  label: Circle Headless - Member API
  slug: circle-community-headless-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circle-community/openapi/circle-community-headless-member-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: circle.so
  spf: true
hosts:
- cert_expires: May 26 23:59:59 2027 GMT
  host: circle.so
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 11:34:58 2027 GMT
  host: api.circle.so
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 26 23:59:59 2027 GMT
  host: app.circle.so
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Circle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Circle
provider_slug: circle-community
slug: circle-community-domain-security
source_filename: circle-community-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: circle.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.circle.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.circle.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: circle.so\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/circle-community/security/circle-community-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Community
- Creators
- Courses
- Membership
- Event
- Chat
- Community Platform
- Real-Time
---
