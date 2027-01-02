---
api_specs:
- filename: climate-fieldview-fields-api-openapi.yml
  format: yaml
  label: Climate FieldView Fields API
  slug: climate-fieldview-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-fields-api-openapi.yml
- filename: climate-fieldview-boundaries-api-openapi.yml
  format: yaml
  label: Climate FieldView Boundaries API
  slug: climate-fieldview-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-boundaries-api-openapi.yml
- filename: climate-fieldview-exports-api-openapi.yml
  format: yaml
  label: Climate FieldView Exports API
  slug: climate-fieldview-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-exports-api-openapi.yml
- filename: climate-fieldview-farmorganizations-api-openapi.yml
  format: yaml
  label: Climate FieldView Farm Organizations API
  slug: climate-fieldview-farmorganizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-farmorganizations-api-openapi.yml
- filename: climate-fieldview-layers-api-openapi.yml
  format: yaml
  label: Climate FieldView Layers API
  slug: climate-fieldview-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-layers-api-openapi.yml
- filename: climate-fieldview-operations-api-openapi.yml
  format: yaml
  label: Climate FieldView Operations API
  slug: climate-fieldview-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-operations-api-openapi.yml
- filename: climate-fieldview-resourceowners-api-openapi.yml
  format: yaml
  label: Climate FieldView Resource Owners API
  slug: climate-fieldview-resourceowners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-resourceowners-api-openapi.yml
- filename: climate-fieldview-uploads-api-openapi.yml
  format: yaml
  label: Climate FieldView Uploads API
  slug: climate-fieldview-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-uploads-api-openapi.yml
description: ''
domains:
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
hosts:
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: climate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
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
  host: api.climate.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Climate FieldView Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Climate FieldView, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Climate FieldView
provider_slug: climate-fieldview
slug: climate-fieldview-domain-security
source_filename: climate-fieldview-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: climate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\n- host: dev.fieldview.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 00:38:24 2027 GMT\n  hsts: false\n- host: api.climate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: climate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - github\n  - google\n  - microsoft\n  - miro\n  - webex\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fieldview.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/climate-fieldview/security/climate-fieldview-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Bayer
- Crop Data
- Field Boundaries
- Harvest
- OAuth
- Planting
- Precision Agriculture
- AgTech
- Authentication
---
