---
api_specs:
- filename: skribble-access-api-openapi.yml
  format: yaml
  label: Skribble Access API
  slug: skribble-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-access-api-openapi.yml
- filename: skribble-additional-information-api-openapi.yml
  format: yaml
  label: Skribble Additional Information API
  slug: skribble-additional-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-additional-information-api-openapi.yml
- filename: skribble-billing-and-credits-api-openapi.yml
  format: yaml
  label: Skribble Billing and Credits API
  slug: skribble-billing-and-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-billing-and-credits-api-openapi.yml
- filename: skribble-document-api-openapi.yml
  format: yaml
  label: Skribble Document API
  slug: skribble-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-document-api-openapi.yml
- filename: skribble-identification-api-openapi.yml
  format: yaml
  label: Skribble Identification API
  slug: skribble-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-identification-api-openapi.yml
- filename: skribble-monitoring-api-openapi.yml
  format: yaml
  label: Skribble Monitoring API
  slug: skribble-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-monitoring-api-openapi.yml
- filename: skribble-report-api-openapi.yml
  format: yaml
  label: Skribble Report API
  slug: skribble-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-report-api-openapi.yml
- filename: skribble-reports-api-openapi.yml
  format: yaml
  label: Skribble Reports API
  slug: skribble-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-reports-api-openapi.yml
- filename: skribble-seal-api-openapi.yml
  format: yaml
  label: Skribble Seal API
  slug: skribble-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-seal-api-openapi.yml
- filename: skribble-sendto-api-openapi.yml
  format: yaml
  label: Skribble Send To API
  slug: skribble-sendto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-sendto-api-openapi.yml
- filename: skribble-signature-api-openapi.yml
  format: yaml
  label: Skribble Signature API
  slug: skribble-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-api-openapi.yml
- filename: skribble-signature-attachment-api-openapi.yml
  format: yaml
  label: Skribble Signature Attachment API
  slug: skribble-signature-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-attachment-api-openapi.yml
- filename: skribble-signature-handling-api-openapi.yml
  format: yaml
  label: Skribble Signature Handling API
  slug: skribble-signature-handling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-handling-api-openapi.yml
- filename: skribble-signature-observer-api-openapi.yml
  format: yaml
  label: Skribble Signature Observer API
  slug: skribble-signature-observer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-observer-api-openapi.yml
- filename: skribble-signature-signer-api-openapi.yml
  format: yaml
  label: Skribble Signature Signer API
  slug: skribble-signature-signer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-signer-api-openapi.yml
- filename: skribble-user-api-openapi.yml
  format: yaml
  label: Skribble User API
  slug: skribble-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-user-api-openapi.yml
- filename: skribble-validation-api-openapi.yml
  format: yaml
  label: Skribble Validation API
  slug: skribble-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skribble.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
  - postman
hosts:
- cert_expires: Jan 20 03:53:53 2027 GMT
  host: www.skribble.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 08:23:43 2027 GMT
  host: api.docs.skribble.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 18:11:24 2027 GMT
  host: api.skribble.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Skribble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skribble, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skribble
provider_slug: skribble
slug: skribble-domain-security
source_filename: skribble-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skribble.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 03:53:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.docs.skribble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:23:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.skribble.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:11:24 2027 GMT\n  hsts: null\ndomains:\n- domain: skribble.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skribble/security/skribble-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Signature
- Digital Signature
- Qualified Electronic Signature
- Signature Validation
- eIDAS
- Switzerland
---
