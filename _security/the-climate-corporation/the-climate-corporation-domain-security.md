---
api_specs:
- filename: the-climate-corporation-boundaries-api-openapi.yml
  format: yaml
  label: The Climate Corporation Boundaries API
  slug: the-climate-corporation-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-boundaries-api-openapi.yml
- filename: the-climate-corporation-exports-api-openapi.yml
  format: yaml
  label: The Climate Corporation Exports API
  slug: the-climate-corporation-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-exports-api-openapi.yml
- filename: the-climate-corporation-farmorganizations-api-openapi.yml
  format: yaml
  label: The Climate Corporation FarmOrganizations API
  slug: the-climate-corporation-farmorganizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-farmorganizations-api-openapi.yml
- filename: the-climate-corporation-fields-api-openapi.yml
  format: yaml
  label: The Climate Corporation Fields API
  slug: the-climate-corporation-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-fields-api-openapi.yml
- filename: the-climate-corporation-layers-api-openapi.yml
  format: yaml
  label: The Climate Corporation Layers API
  slug: the-climate-corporation-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-layers-api-openapi.yml
- filename: the-climate-corporation-operations-api-openapi.yml
  format: yaml
  label: The Climate Corporation Operations API
  slug: the-climate-corporation-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-operations-api-openapi.yml
- filename: the-climate-corporation-resourceowners-api-openapi.yml
  format: yaml
  label: The Climate Corporation ResourceOwners API
  slug: the-climate-corporation-resourceowners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-resourceowners-api-openapi.yml
- filename: the-climate-corporation-uploads-api-openapi.yml
  format: yaml
  label: The Climate Corporation Uploads API
  slug: the-climate-corporation-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-climate-corporation/openapi/the-climate-corporation-uploads-api-openapi.yml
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
  domain: fieldview.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: climate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - dropbox
  - github
  - google
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: May 25 00:38:24 2027 GMT
  host: dev.fieldview.com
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
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: platform.climate.com
  hsts: null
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
name: The Climate Corporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Climate Corporation, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: The Climate Corporation
provider_slug: the-climate-corporation
slug: the-climate-corporation-domain-security
source_filename: the-climate-corporation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dev.fieldview.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 00:38:24 2027 GMT\n  hsts: false\n- host: platform.climate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fieldview.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: climate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - github\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-climate-corporation/security/the-climate-corporation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Climate
- Agriculture
- AgTech
- Digital Agriculture
- Farm Management
- Geospatial
---
