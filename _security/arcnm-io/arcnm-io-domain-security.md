---
api_specs:
- filename: arcnm-io-calculations-api-openapi.yml
  format: yaml
  label: ARCNM Calculations API
  slug: arcnm-io-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-calculations-api-openapi.yml
- filename: arcnm-io-calibration-api-openapi.yml
  format: yaml
  label: ARCNM Calibration API
  slug: arcnm-io-calibration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-calibration-api-openapi.yml
- filename: arcnm-io-datasets-api-openapi.yml
  format: yaml
  label: ARCNM Datasets API
  slug: arcnm-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-datasets-api-openapi.yml
- filename: arcnm-io-environments-api-openapi.yml
  format: yaml
  label: ARCNM Environments API
  slug: arcnm-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-environments-api-openapi.yml
- filename: arcnm-io-folders-api-openapi.yml
  format: yaml
  label: ARCNM Folders API
  slug: arcnm-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-folders-api-openapi.yml
- filename: arcnm-io-geometry-api-openapi.yml
  format: yaml
  label: ARCNM Geometry API
  slug: arcnm-io-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-geometry-api-openapi.yml
- filename: arcnm-io-import-api-openapi.yml
  format: yaml
  label: ARCNM Import API
  slug: arcnm-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-import-api-openapi.yml
- filename: arcnm-io-machine-library-api-openapi.yml
  format: yaml
  label: ARCNM Machine Library API
  slug: arcnm-io-machine-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-machine-library-api-openapi.yml
- filename: arcnm-io-machines-api-openapi.yml
  format: yaml
  label: ARCNM Machines API
  slug: arcnm-io-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-machines-api-openapi.yml
- filename: arcnm-io-materials-api-openapi.yml
  format: yaml
  label: ARCNM Materials API
  slug: arcnm-io-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-materials-api-openapi.yml
- filename: arcnm-io-nesting-api-openapi.yml
  format: yaml
  label: ARCNM Nesting API
  slug: arcnm-io-nesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-nesting-api-openapi.yml
- filename: arcnm-io-parts-api-openapi.yml
  format: yaml
  label: ARCNM Parts API
  slug: arcnm-io-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-parts-api-openapi.yml
- filename: arcnm-io-remnants-api-openapi.yml
  format: yaml
  label: ARCNM Remnants API
  slug: arcnm-io-remnants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-remnants-api-openapi.yml
- filename: arcnm-io-subcontractors-api-openapi.yml
  format: yaml
  label: ARCNM Subcontractors API
  slug: arcnm-io-subcontractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-subcontractors-api-openapi.yml
- filename: arcnm-io-tools-api-openapi.yml
  format: yaml
  label: ARCNM Tools API
  slug: arcnm-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-tools-api-openapi.yml
- filename: arcnm-io-upload-links-api-openapi.yml
  format: yaml
  label: ARCNM Upload Links API
  slug: arcnm-io-upload-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-upload-links-api-openapi.yml
- filename: arcnm-io-uploads-api-openapi.yml
  format: yaml
  label: ARCNM Uploads API
  slug: arcnm-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcnm-io/openapi/arcnm-io-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arcnm.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 20:07:07 2027 GMT
  host: arcnm.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 19 20:07:07 2027 GMT
  host: api.arcnm.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ARCNM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ARCNM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ARCNM
provider_slug: arcnm-io
slug: arcnm-io-domain-security
source_filename: arcnm-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcnm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 20:07:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.arcnm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 20:07:07 2027 GMT\n  hsts: null\ndomains:\n- domain: arcnm.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcnm-io/security/arcnm-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Manufacturing
- Costing
- CAD
- Engineering
---
