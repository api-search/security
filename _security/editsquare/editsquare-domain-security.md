---
api_specs:
- filename: editsquare-projects-api-openapi.yml
  format: yaml
  label: Edit Square Projects API
  slug: editsquare-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-projects-api-openapi.yml
- filename: editsquare-renders-api-openapi.yml
  format: yaml
  label: Edit Square Renders API
  slug: editsquare-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-renders-api-openapi.yml
- filename: editsquare-teams-api-openapi.yml
  format: yaml
  label: Edit Square Teams API
  slug: editsquare-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-teams-api-openapi.yml
- filename: editsquare-templates-api-openapi.yml
  format: yaml
  label: Edit Square Templates API
  slug: editsquare-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-templates-api-openapi.yml
- filename: editsquare-users-api-openapi.yml
  format: yaml
  label: Edit Square Users API
  slug: editsquare-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: editsquare.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 20:20:14 2027 GMT
  host: editsquare.com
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
- cert_expires: Feb 18 16:32:44 2027 GMT
  host: docs.editsquare.com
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
- cert_expires: Feb 26 09:35:47 2027 GMT
  host: api.editsquare.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Edit Square Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Edit Square, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Edit Square
provider_slug: editsquare
slug: editsquare-domain-security
source_filename: editsquare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: editsquare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:20:14 2027 GMT\n  hsts: false\n- host: docs.editsquare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:32:44 2027 GMT\n  hsts: false\n- host: api.editsquare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:35:47 2027 GMT\n  hsts: null\ndomains:\n- domain: editsquare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/editsquare/security/editsquare-domain-security.yml
summary_line: TLSv1.3
tags:
- Motion Graphics
- Video Editing
- Cloud Rendering
---
