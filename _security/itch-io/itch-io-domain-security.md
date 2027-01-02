---
api_specs:
- filename: itch-io-auth-api-openapi.yml
  format: yaml
  label: Itch.io Auth API
  slug: itch-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-auth-api-openapi.yml
- filename: itch-io-builds-api-openapi.yml
  format: yaml
  label: Itch.io Builds API
  slug: itch-io-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-builds-api-openapi.yml
- filename: itch-io-bundles-api-openapi.yml
  format: yaml
  label: Itch.io Bundles API
  slug: itch-io-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-bundles-api-openapi.yml
- filename: itch-io-collections-api-openapi.yml
  format: yaml
  label: Itch.io Collections API
  slug: itch-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-collections-api-openapi.yml
- filename: itch-io-downloads-api-openapi.yml
  format: yaml
  label: Itch.io Downloads API
  slug: itch-io-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-downloads-api-openapi.yml
- filename: itch-io-games-api-openapi.yml
  format: yaml
  label: Itch.io Games API
  slug: itch-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-games-api-openapi.yml
- filename: itch-io-profile-api-openapi.yml
  format: yaml
  label: Itch.io Profile API
  slug: itch-io-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-profile-api-openapi.yml
- filename: itch-io-search-api-openapi.yml
  format: yaml
  label: Itch.io Search API
  slug: itch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-search-api-openapi.yml
- filename: itch-io-uploads-api-openapi.yml
  format: yaml
  label: Itch.io Uploads API
  slug: itch-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-uploads-api-openapi.yml
- filename: itch-io-users-api-openapi.yml
  format: yaml
  label: Itch.io Users API
  slug: itch-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-users-api-openapi.yml
- filename: itch-io-wharf-api-openapi.yml
  format: yaml
  label: Itch.io Wharf API
  slug: itch-io-wharf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itch-io/openapi/itch-io-wharf-api-openapi.yml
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
  domain: itch.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 18:33:47 2027 GMT
  host: itch.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 18:33:47 2027 GMT
  host: api.itch.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Itch.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Itch.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Itch.io
provider_slug: itch-io
slug: itch-io-domain-security
source_filename: itch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:33:47 2027 GMT\n  hsts: false\n- host: api.itch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:33:47 2027 GMT\n  hsts: null\ndomains:\n- domain: itch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itch-io/security/itch-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Games
- Indie Games
- Game Distribution
- Game Marketplace
- Developers
---
