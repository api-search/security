---
api_specs:
- filename: tuneping-com-account-api-openapi.yml
  format: yaml
  label: Tuneping Account API
  slug: tuneping-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-account-api-openapi.yml
- filename: tuneping-com-artists-api-openapi.yml
  format: yaml
  label: Tuneping Artists API
  slug: tuneping-com-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-artists-api-openapi.yml
- filename: tuneping-com-charts-api-openapi.yml
  format: yaml
  label: Tuneping Charts API
  slug: tuneping-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-charts-api-openapi.yml
- filename: tuneping-com-health-api-openapi.yml
  format: yaml
  label: Tuneping Health API
  slug: tuneping-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-health-api-openapi.yml
- filename: tuneping-com-history-api-openapi.yml
  format: yaml
  label: Tuneping History API
  slug: tuneping-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-history-api-openapi.yml
- filename: tuneping-com-now-playing-api-openapi.yml
  format: yaml
  label: Tuneping Now Playing API
  slug: tuneping-com-now-playing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-now-playing-api-openapi.yml
- filename: tuneping-com-search-api-openapi.yml
  format: yaml
  label: Tuneping Search API
  slug: tuneping-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-search-api-openapi.yml
- filename: tuneping-com-stations-api-openapi.yml
  format: yaml
  label: Tuneping Stations API
  slug: tuneping-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-stations-api-openapi.yml
- filename: tuneping-com-stream-api-openapi.yml
  format: yaml
  label: Tuneping Stream API
  slug: tuneping-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-stream-api-openapi.yml
- filename: tuneping-com-tracks-api-openapi.yml
  format: yaml
  label: Tuneping Tracks API
  slug: tuneping-com-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-tracks-api-openapi.yml
- filename: tuneping-com-webhooks-api-openapi.yml
  format: yaml
  label: Tuneping Webhooks API
  slug: tuneping-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-webhooks-api-openapi.yml
- filename: tuneping-com-wishlists-api-openapi.yml
  format: yaml
  label: Tuneping Wishlists API
  slug: tuneping-com-wishlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-wishlists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tuneping.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 14:40:44 2027 GMT
  host: tuneping.com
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
- cert_expires: Jan 26 09:00:56 2027 GMT
  host: api.tuneping.com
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
name: Tuneping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tuneping, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tuneping
provider_slug: tuneping-com
slug: tuneping-com-domain-security
source_filename: tuneping-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tuneping.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:40:44 2027 GMT\n  hsts: false\n- host: api.tuneping.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:00:56 2027 GMT\n  hsts: null\ndomains:\n- domain: tuneping.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tuneping-com/security/tuneping-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Internet Radio
- Airplay Search
- Play History
- Wishlist Alerts
- Music Metadata
---
