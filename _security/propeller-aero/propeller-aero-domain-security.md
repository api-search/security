---
api_specs:
- filename: propeller-aero-organizations-api-openapi.yml
  format: yaml
  label: Propeller Aero Organizations API
  slug: propeller-aero-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-organizations-api-openapi.yml
- filename: propeller-aero-position-monitoring-api-openapi.yml
  format: yaml
  label: Propeller Aero Position Monitoring API
  slug: propeller-aero-position-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-position-monitoring-api-openapi.yml
- filename: propeller-aero-shapes-api-openapi.yml
  format: yaml
  label: Propeller Aero Shapes API
  slug: propeller-aero-shapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-shapes-api-openapi.yml
- filename: propeller-aero-sites-api-openapi.yml
  format: yaml
  label: Propeller Aero Sites API
  slug: propeller-aero-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-sites-api-openapi.yml
- filename: propeller-aero-surveys-api-openapi.yml
  format: yaml
  label: Propeller Aero Surveys API
  slug: propeller-aero-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-surveys-api-openapi.yml
- filename: propeller-aero-widgets-api-openapi.yml
  format: yaml
  label: Propeller Aero Widgets API
  slug: propeller-aero-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-widgets-api-openapi.yml
- filename: propeller-aero-workspaces-api-openapi.yml
  format: yaml
  label: Propeller Aero Workspaces API
  slug: propeller-aero-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: propelleraero.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 24 17:45:54 2027 GMT
  host: www.propelleraero.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: propelleraero.readme.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun  5 06:37:54 2027 GMT
  host: api.propelleraero.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Propeller Aero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propeller Aero, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Propeller Aero
provider_slug: propeller-aero
slug: propeller-aero-domain-security
source_filename: propeller-aero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propelleraero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:45:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: propelleraero.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.propelleraero.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 06:37:54 2027 GMT\n  hsts: null\ndomains:\n- domain: propelleraero.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propeller-aero/security/propeller-aero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Drone Survey
- Geospatial
- Earthworks
- Construction
- Mining
- Photogrammetry
- Surveying
- Analytics
---
