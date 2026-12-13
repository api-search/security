---
api_specs:
- filename: xp-tickets-balance-api-openapi.yml
  format: yaml
  label: XP Balance API
  slug: xp-tickets-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-balance-api-openapi.yml
- filename: xp-tickets-bids-api-openapi.yml
  format: yaml
  label: XP Bids API
  slug: xp-tickets-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-bids-api-openapi.yml
- filename: xp-tickets-events-api-openapi.yml
  format: yaml
  label: XP Events API
  slug: xp-tickets-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-events-api-openapi.yml
- filename: xp-tickets-health-api-openapi.yml
  format: yaml
  label: XP Health API
  slug: xp-tickets-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-health-api-openapi.yml
- filename: xp-tickets-listings-api-openapi.yml
  format: yaml
  label: XP Listings API
  slug: xp-tickets-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-listings-api-openapi.yml
- filename: xp-tickets-performers-api-openapi.yml
  format: yaml
  label: XP Performers API
  slug: xp-tickets-performers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-performers-api-openapi.yml
- filename: xp-tickets-request-for-bids-api-openapi.yml
  format: yaml
  label: XP Request For Bids API
  slug: xp-tickets-request-for-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-request-for-bids-api-openapi.yml
- filename: xp-tickets-tickets-api-openapi.yml
  format: yaml
  label: XP Tickets API
  slug: xp-tickets-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-tickets-api-openapi.yml
- filename: xp-tickets-venues-api-openapi.yml
  format: yaml
  label: XP Venues API
  slug: xp-tickets-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-venues-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xp.tickets
  spf: true
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: xp.tickets
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: XP
provider_slug: xp-tickets
slug: xp-tickets-domain-security
source_filename: xp-tickets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xp.tickets\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: xp.tickets\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xp-tickets/security/xp-tickets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ticketing
- Marketplace
- Event
- Fans
- Transparency
---
