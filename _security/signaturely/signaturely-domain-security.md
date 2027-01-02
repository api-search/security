---
api_specs:
- filename: signaturely-documents-api-openapi.yml
  format: yaml
  label: Signaturely Documents API
  slug: signaturely-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-documents-api-openapi.yml
- filename: signaturely-folders-api-openapi.yml
  format: yaml
  label: Signaturely Folders API
  slug: signaturely-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-folders-api-openapi.yml
- filename: signaturely-signature-requests-api-openapi.yml
  format: yaml
  label: Signaturely Signature Requests API
  slug: signaturely-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-signature-requests-api-openapi.yml
- filename: signaturely-team-api-openapi.yml
  format: yaml
  label: Signaturely Team API
  slug: signaturely-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-team-api-openapi.yml
- filename: signaturely-templates-api-openapi.yml
  format: yaml
  label: Signaturely Templates API
  slug: signaturely-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-templates-api-openapi.yml
- filename: signaturely-user-api-openapi.yml
  format: yaml
  label: Signaturely User API
  slug: signaturely-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-user-api-openapi.yml
- filename: signaturely-webhooks-api-openapi.yml
  format: yaml
  label: Signaturely Webhooks API
  slug: signaturely-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signaturely/openapi/signaturely-webhooks-api-openapi.yml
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
  domain: signaturely.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 21 04:11:40 2027 GMT
  host: signaturely.com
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
- cert_expires: Feb  8 08:03:56 2027 GMT
  host: docs.signaturely.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 08:03:56 2027 GMT
  host: api.signaturely.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Signaturely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signaturely, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Signaturely
provider_slug: signaturely
slug: signaturely-domain-security
source_filename: signaturely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signaturely.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:11:40 2027 GMT\n  hsts: false\n- host: docs.signaturely.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:03:56 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.signaturely.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:03:56 2027 GMT\n  hsts: null\ndomains:\n- domain: signaturely.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signaturely/security/signaturely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- E-Signature API
- Contracts
- Signature Requests
- Software-as-a-Service
---
