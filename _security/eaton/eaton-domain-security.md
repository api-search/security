---
api_specs:
- filename: eaton-rack-pdu-g4-api-openapi.yml
  format: yaml
  label: Eaton Rack PDU G4 REST API
  slug: eaton-rack-pdu-g4-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-rack-pdu-g4-api-openapi.yml
- filename: eaton-authorization-api-openapi.yml
  format: yaml
  label: Eaton Authorization API
  slug: eaton-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-authorization-api-openapi.yml
- filename: eaton-device-commands-api-openapi.yml
  format: yaml
  label: Eaton Device Commands API
  slug: eaton-device-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-device-commands-api-openapi.yml
- filename: eaton-devices-api-openapi.yml
  format: yaml
  label: Eaton Devices API
  slug: eaton-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-devices-api-openapi.yml
- filename: eaton-energy-data-api-openapi.yml
  format: yaml
  label: Eaton Energy Data API
  slug: eaton-energy-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-energy-data-api-openapi.yml
- filename: eaton-ev-only-api-openapi.yml
  format: yaml
  label: Eaton EV Only API
  slug: eaton-ev-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-ev-only-api-openapi.yml
- filename: eaton-events-api-openapi.yml
  format: yaml
  label: Eaton Events API
  slug: eaton-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-events-api-openapi.yml
- filename: eaton-locations-api-openapi.yml
  format: yaml
  label: Eaton Locations API
  slug: eaton-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-locations-api-openapi.yml
- filename: eaton-organizations-api-openapi.yml
  format: yaml
  label: Eaton Organizations API
  slug: eaton-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaton/openapi/eaton-organizations-api-openapi.yml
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
  domain: eaton.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: eaton.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: www.eaton.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.em.eaton.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Eaton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eaton, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eaton
provider_slug: eaton
slug: eaton-domain-security
source_filename: eaton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eaton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: null\n- host: www.eaton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\n- host: api.em.eaton.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: eaton.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eaton/security/eaton-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Power Management
- Electrical
- Smart Breaker
- EV Charging
- Demand Response
- Data Center
- DCIM
- PDU
- UPS
- Utility
- Industrial
- Buildings
- Mobility
- AI Factory
- Energy
- IoT
- Sustainability
---
