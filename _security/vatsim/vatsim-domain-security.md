---
api_specs:
- filename: vatsim-events-api-openapi.yml
  format: yaml
  label: VATSIM Events API
  slug: vatsim-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-events-api-openapi.yml
- filename: vatsim-metar-api-openapi.yml
  format: yaml
  label: VATSIM METAR API
  slug: vatsim-metar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-metar-api-openapi.yml
- filename: vatsim-airport-info-api-openapi.yml
  format: yaml
  label: VATSIM Airport info API
  slug: vatsim-airport-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-airport-info-api-openapi.yml
- filename: vatsim-atc-api-openapi.yml
  format: yaml
  label: VATSIM Atc API
  slug: vatsim-atc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-atc-api-openapi.yml
- filename: vatsim-audio-api-openapi.yml
  format: yaml
  label: VATSIM Audio API
  slug: vatsim-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-audio-api-openapi.yml
- filename: vatsim-community-api-openapi.yml
  format: yaml
  label: VATSIM Community API
  slug: vatsim-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-community-api-openapi.yml
- filename: vatsim-data-feed-api-openapi.yml
  format: yaml
  label: VATSIM Data feed API
  slug: vatsim-data-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-data-feed-api-openapi.yml
- filename: vatsim-event-info-api-openapi.yml
  format: yaml
  label: VATSIM Event info API
  slug: vatsim-event-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-event-info-api-openapi.yml
- filename: vatsim-events-api-openapi.yml
  format: yaml
  label: VATSIM Events API
  slug: vatsim-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-events-api-openapi.yml
- filename: vatsim-members-api-openapi.yml
  format: yaml
  label: VATSIM Members API
  slug: vatsim-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-members-api-openapi.yml
- filename: vatsim-metar-api-openapi.yml
  format: yaml
  label: VATSIM METAR API
  slug: vatsim-metar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-metar-api-openapi.yml
- filename: vatsim-orgs-api-openapi.yml
  format: yaml
  label: VATSIM Orgs API
  slug: vatsim-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-orgs-api-openapi.yml
- filename: vatsim-servers-api-openapi.yml
  format: yaml
  label: VATSIM Servers API
  slug: vatsim-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-servers-api-openapi.yml
- filename: vatsim-user-api-openapi.yml
  format: yaml
  label: VATSIM User API
  slug: vatsim-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-user-api-openapi.yml
- filename: vatsim-users-api-openapi.yml
  format: yaml
  label: VATSIM Users API
  slug: vatsim-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-users-api-openapi.yml
- filename: vatsim-oauth2-api-openapi.yml
  format: yaml
  label: VATSIM O Auth2 API
  slug: vatsim-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatsim/openapi/vatsim-oauth2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vatsim.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vatsim.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  9 16:45:13 2027 GMT
  host: vatsim.dev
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
- cert_expires: Jan 20 20:32:41 2027 GMT
  host: api.vatsim.net
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 20:32:41 2027 GMT
  host: metar.vatsim.net
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VATSIM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VATSIM, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: VATSIM
provider_slug: vatsim
slug: vatsim-domain-security
source_filename: vatsim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vatsim.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:45:13 2027 GMT\n  hsts: false\n- host: api.vatsim.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:32:41 2027 GMT\n  hsts: false\n- host: metar.vatsim.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:32:41 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: vatsim.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vatsim.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vatsim/security/vatsim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Aviation
- Flight Simulation
- Air Traffic Control
- Real-Time Data
- Community
---
