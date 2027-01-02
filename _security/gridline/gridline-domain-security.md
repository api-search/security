---
api_specs:
- filename: gridline-deepfake-api-openapi.yml
  format: yaml
  label: Gridlines Deepfake API
  slug: gridline-deepfake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-deepfake-api-openapi.yml
- filename: gridline-digilocker-api-openapi.yml
  format: yaml
  label: Gridlines Digilocker API
  slug: gridline-digilocker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-digilocker-api-openapi.yml
- filename: gridline-e-sign-api-openapi.yml
  format: yaml
  label: Gridlines E Sign API
  slug: gridline-e-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-e-sign-api-openapi.yml
- filename: gridline-face-api-api-openapi.yml
  format: yaml
  label: Gridlines Face API
  slug: gridline-face-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-face-api-api-openapi.yml
- filename: gridline-individual-api-openapi.yml
  format: yaml
  label: Gridlines Individual API
  slug: gridline-individual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-individual-api-openapi.yml
- filename: gridline-liveness-api-openapi.yml
  format: yaml
  label: Gridlines Liveness API
  slug: gridline-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-liveness-api-openapi.yml
- filename: gridline-pull-education-documents-api-openapi.yml
  format: yaml
  label: Gridlines Pull Education Documents API
  slug: gridline-pull-education-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-pull-education-documents-api-openapi.yml
- filename: gridline-uidai-ovse-api-openapi.yml
  format: yaml
  label: Gridlines UIDAI OVSE API
  slug: gridline-uidai-ovse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-uidai-ovse-api-openapi.yml
- filename: gridline-utility-api-openapi.yml
  format: yaml
  label: Gridlines Utility API
  slug: gridline-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-utility-api-openapi.yml
- filename: gridline-workflow-mgmt-api-openapi.yml
  format: yaml
  label: Gridlines Workflow Mgmt API
  slug: gridline-workflow-mgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridline/openapi/gridline-workflow-mgmt-api-openapi.yml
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
  domain: gridlines.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: gridlines.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: gridlines.stoplight.io
  hsts: null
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
- cert_expires: Jun  8 00:02:13 2027 GMT
  host: api.gridlines.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gridlines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gridlines, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gridlines
provider_slug: gridline
slug: gridline-domain-security
source_filename: gridline-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gridlines.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gridlines.stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\n- host: api.gridlines.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 00:02:13 2027 GMT\n  hsts: null\ndomains:\n- domain: gridlines.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: stoplight.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gridline/security/gridline-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Onboarding
- Identity Verification
- KYC
- E-signing
- Fraud Prevention
- VideoKYC
- Digital Onboarding
- Fintech
---
