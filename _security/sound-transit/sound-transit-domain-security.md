---
api_specs:
- filename: sound-transit-agencies-api-openapi.yml
  format: yaml
  label: Sound Transit Agencies API
  slug: sound-transit-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-agencies-api-openapi.yml
- filename: sound-transit-arrivals-and-departures-api-openapi.yml
  format: yaml
  label: Sound Transit Arrivals And Departures API
  slug: sound-transit-arrivals-and-departures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-arrivals-and-departures-api-openapi.yml
- filename: sound-transit-routes-api-openapi.yml
  format: yaml
  label: Sound Transit Routes API
  slug: sound-transit-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-routes-api-openapi.yml
- filename: sound-transit-stops-api-openapi.yml
  format: yaml
  label: Sound Transit Stops API
  slug: sound-transit-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-stops-api-openapi.yml
- filename: sound-transit-system-api-openapi.yml
  format: yaml
  label: Sound Transit System API
  slug: sound-transit-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-system-api-openapi.yml
- filename: sound-transit-trips-api-openapi.yml
  format: yaml
  label: Sound Transit Trips API
  slug: sound-transit-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-trips-api-openapi.yml
- filename: sound-transit-vehicles-api-openapi.yml
  format: yaml
  label: Sound Transit Vehicles API
  slug: sound-transit-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sound-transit/openapi/sound-transit-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soundtransit.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - docusign
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onebusaway.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 11:13:17 2027 GMT
  host: www.soundtransit.org
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 05:56:54 2027 GMT
  host: api.pugetsound.onebusaway.org
  hsts: false
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sound Transit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sound Transit, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sound Transit
provider_slug: sound-transit
slug: sound-transit-domain-security
source_filename: sound-transit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soundtransit.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:13:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.pugetsound.onebusaway.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 05:56:54 2027 GMT\n  hsts: false\ndomains:\n- domain: soundtransit.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onebusaway.org\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sound-transit/security/sound-transit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transit
- Transportation
- GTFS
- Real-Time
- Public Transit
- Government
- Seattle
---
