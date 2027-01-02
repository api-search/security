---
api_specs:
- filename: ford-charging-api-openapi.yml
  format: yaml
  label: Ford Charging API
  slug: ford-charging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ford/openapi/ford-charging-api-openapi.yml
- filename: ford-commands-api-openapi.yml
  format: yaml
  label: Ford Commands API
  slug: ford-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ford/openapi/ford-commands-api-openapi.yml
- filename: ford-images-api-openapi.yml
  format: yaml
  label: Ford Images API
  slug: ford-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ford/openapi/ford-images-api-openapi.yml
- filename: ford-status-api-openapi.yml
  format: yaml
  label: Ford Status API
  slug: ford-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ford/openapi/ford-status-api-openapi.yml
- filename: ford-vehicles-api-openapi.yml
  format: yaml
  label: Ford Vehicles API
  slug: ford-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ford/openapi/ford-vehicles-api-openapi.yml
- filename: ford-oauth-api-openapi.yml
  format: yaml
  label: Ford O Auth API
  slug: ford-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ford/openapi/ford-oauth-api-openapi.yml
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
  domain: ford.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
  - webex
hosts:
- cert_expires: Feb 20 16:08:13 2027 GMT
  host: developer.ford.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 18:25:42 2027 GMT
  host: developerportal.ford.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 12:44:26 2027 GMT
  host: www.ford.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ford Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ford, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ford
provider_slug: ford
slug: ford-domain-security
source_filename: ford-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.ford.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:08:13 2027 GMT\n  hsts: false\n- host: developerportal.ford.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 18:25:42 2027 GMT\n  hsts: false\n- host: www.ford.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:44:26 2027 GMT\n  hsts: null\ndomains:\n- domain: ford.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ford/security/ford-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automobiles
- Cars
- Vehicles
- Connected Vehicles
- Automotive
- Telematics
- Electric Vehicles
- Fleet Management
- Vehicle Data
- Vehicle Health
- Remote Commands
- OEM
- Mobility
- Ford Pro
- Ford Connect
- Blue Cruise
- EV Charging
- Phone As A Key
- Sync
---
