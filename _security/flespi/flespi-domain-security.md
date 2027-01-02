---
api_specs:
- filename: flespi-assets-api-openapi.yml
  format: yaml
  label: flespi Assets API
  slug: flespi-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-assets-api-openapi.yml
- filename: flespi-calculators-api-openapi.yml
  format: yaml
  label: flespi Calculators API
  slug: flespi-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-calculators-api-openapi.yml
- filename: flespi-changelog-api-openapi.yml
  format: yaml
  label: flespi Changelog API
  slug: flespi-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-changelog-api-openapi.yml
- filename: flespi-channels-api-openapi.yml
  format: yaml
  label: flespi Channels API
  slug: flespi-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-channels-api-openapi.yml
- filename: flespi-devices-api-openapi.yml
  format: yaml
  label: flespi Devices API
  slug: flespi-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-devices-api-openapi.yml
- filename: flespi-geofences-api-openapi.yml
  format: yaml
  label: flespi Geofences API
  slug: flespi-geofences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-geofences-api-openapi.yml
- filename: flespi-groups-api-openapi.yml
  format: yaml
  label: flespi Groups API
  slug: flespi-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-groups-api-openapi.yml
- filename: flespi-modems-api-openapi.yml
  format: yaml
  label: flespi Modems API
  slug: flespi-modems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-modems-api-openapi.yml
- filename: flespi-plugins-api-openapi.yml
  format: yaml
  label: flespi Plugins API
  slug: flespi-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-plugins-api-openapi.yml
- filename: flespi-protocols-api-openapi.yml
  format: yaml
  label: flespi Protocols API
  slug: flespi-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-protocols-api-openapi.yml
- filename: flespi-streams-api-openapi.yml
  format: yaml
  label: flespi Streams API
  slug: flespi-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flespi/openapi/flespi-streams-api-openapi.yml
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
  domain: flespi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flespi.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Mar  8 14:10:59 2027 GMT
  host: flespi.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 09:49:40 2027 GMT
  host: flespi.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: flespi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for flespi, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: flespi
provider_slug: flespi
slug: flespi-domain-security
source_filename: flespi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flespi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:10:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: flespi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 09:49:40 2027 GMT\n  hsts: false\ndomains:\n- domain: flespi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: flespi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flespi/security/flespi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telematics
- IoT
- Data Ingestion
- Real-Time Analytics
---
