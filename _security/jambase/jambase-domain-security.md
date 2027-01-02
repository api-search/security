---
api_specs:
- filename: jambase-artists-api-openapi.yml
  format: yaml
  label: JamBase Artists API
  slug: jambase-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-artists-api-openapi.yml
- filename: jambase-events-api-openapi.yml
  format: yaml
  label: JamBase Events API
  slug: jambase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-events-api-openapi.yml
- filename: jambase-genres-api-openapi.yml
  format: yaml
  label: JamBase Genres API
  slug: jambase-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-genres-api-openapi.yml
- filename: jambase-geographies-api-openapi.yml
  format: yaml
  label: JamBase Geographies API
  slug: jambase-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-geographies-api-openapi.yml
- filename: jambase-lookups-api-openapi.yml
  format: yaml
  label: JamBase Lookups API
  slug: jambase-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-lookups-api-openapi.yml
- filename: jambase-streams-api-openapi.yml
  format: yaml
  label: JamBase Streams API
  slug: jambase-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-streams-api-openapi.yml
- filename: jambase-venues-api-openapi.yml
  format: yaml
  label: JamBase Venues API
  slug: jambase-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-venues-api-openapi.yml
- filename: jambase-festivalseries-api-openapi.yml
  format: yaml
  label: JamBase Festival Series API
  slug: jambase-festivalseries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-festivalseries-api-openapi.yml
- filename: jambase-usage-api-openapi.yml
  format: yaml
  label: JamBase Usage API
  slug: jambase-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jambase/openapi/jambase-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jambase.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Mar  7 18:37:39 2027 GMT
  host: data.jambase.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 14:02:26 2027 GMT
  host: www.jambase.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  4 15:52:20 2027 GMT
  host: api.data.jambase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JamBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JamBase, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: JamBase
provider_slug: jambase
slug: jambase-domain-security
source_filename: jambase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.jambase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:37:39 2027 GMT\n  hsts: false\n- host: www.jambase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:02:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.data.jambase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:52:20 2027 GMT\n  hsts: null\ndomains:\n- domain: jambase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jambase/security/jambase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artists
- Concerts
- Event
- Festivals
- Live Music
- Music
- Setlists
- Ticketing
- Tours
- Venues
---
