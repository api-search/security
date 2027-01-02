---
api_specs:
- filename: warmmusic-net-agreements-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Agreements API
  slug: warmmusic-net-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-agreements-api-openapi.yml
- filename: warmmusic-net-analytics-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Analytics API
  slug: warmmusic-net-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-analytics-api-openapi.yml
- filename: warmmusic-net-auth-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Auth API
  slug: warmmusic-net-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-auth-api-openapi.yml
- filename: warmmusic-net-charts-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Charts API
  slug: warmmusic-net-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-charts-api-openapi.yml
- filename: warmmusic-net-events-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Events API
  slug: warmmusic-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-events-api-openapi.yml
- filename: warmmusic-net-monitors-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Monitors API
  slug: warmmusic-net-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-monitors-api-openapi.yml
- filename: warmmusic-net-plays-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Plays API
  slug: warmmusic-net-plays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-plays-api-openapi.yml
- filename: warmmusic-net-radio-stations-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Radio Stations API
  slug: warmmusic-net-radio-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-radio-stations-api-openapi.yml
- filename: warmmusic-net-reports-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Reports API
  slug: warmmusic-net-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-reports-api-openapi.yml
- filename: warmmusic-net-songs-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Songs API
  slug: warmmusic-net-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-songs-api-openapi.yml
- filename: warmmusic-net-webhooks-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Webhooks API
  slug: warmmusic-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: warmmusic.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 23:20:26 2027 GMT
  host: warmmusic.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 12:00:44 2027 GMT
  host: public-api.warmmusic.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WARM (World Airplay Radio Monitor) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WARM (World Airplay Radio Monitor), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WARM (World Airplay Radio Monitor)
provider_slug: warmmusic-net
slug: warmmusic-net-domain-security
source_filename: warmmusic-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warmmusic.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:20:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.warmmusic.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:00:44 2027 GMT\n  hsts: null\ndomains:\n- domain: warmmusic.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warmmusic-net/security/warmmusic-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Radio
- Analytics
- Monitoring
- Media
---
