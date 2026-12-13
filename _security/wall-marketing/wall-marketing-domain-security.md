---
api_specs:
- filename: wall-marketing-account-api-openapi.yml
  format: yaml
  label: Wall Marketing Account API
  slug: wall-marketing-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-account-api-openapi.yml
- filename: wall-marketing-bookings-api-openapi.yml
  format: yaml
  label: Wall Marketing Bookings API
  slug: wall-marketing-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-bookings-api-openapi.yml
- filename: wall-marketing-creatives-api-openapi.yml
  format: yaml
  label: Wall Marketing Creatives API
  slug: wall-marketing-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-creatives-api-openapi.yml
- filename: wall-marketing-quotes-api-openapi.yml
  format: yaml
  label: Wall Marketing Quotes API
  slug: wall-marketing-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-quotes-api-openapi.yml
- filename: wall-marketing-venues-api-openapi.yml
  format: yaml
  label: Wall Marketing Venues API
  slug: wall-marketing-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-venues-api-openapi.yml
- filename: wall-marketing-webhooks-api-openapi.yml
  format: yaml
  label: Wall Marketing Webhooks API
  slug: wall-marketing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wall.marketing
  spf: true
hosts:
- cert_expires: Feb 21 10:28:17 2027 GMT
  host: wall.marketing
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wall Marketing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wall Marketing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wall Marketing
provider_slug: wall-marketing
slug: wall-marketing-domain-security
source_filename: wall-marketing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wall.marketing\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:28:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wall.marketing\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wall-marketing/security/wall-marketing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Digital Out Of Home
- Marketing
- Venue
---
