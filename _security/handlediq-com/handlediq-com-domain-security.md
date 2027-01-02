---
api_specs:
- filename: handlediq-com-booking-status-api-openapi.yml
  format: yaml
  label: handlediq-com Booking Status API
  slug: handlediq-com-booking-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-booking-status-api-openapi.yml
- filename: handlediq-com-cancel-booking-api-openapi.yml
  format: yaml
  label: handlediq-com Cancel Booking API
  slug: handlediq-com-cancel-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-cancel-booking-api-openapi.yml
- filename: handlediq-com-find-help-api-openapi.yml
  format: yaml
  label: handlediq-com Find Help API
  slug: handlediq-com-find-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-find-help-api-openapi.yml
- filename: handlediq-com-get-quote-api-openapi.yml
  format: yaml
  label: handlediq-com Get Quote API
  slug: handlediq-com-get-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-get-quote-api-openapi.yml
- filename: handlediq-com-hold-time-api-openapi.yml
  format: yaml
  label: handlediq-com Hold Time API
  slug: handlediq-com-hold-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-hold-time-api-openapi.yml
- filename: handlediq-com-move-booking-api-openapi.yml
  format: yaml
  label: handlediq-com Move Booking API
  slug: handlediq-com-move-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-move-booking-api-openapi.yml
- filename: handlediq-com-request-service-api-openapi.yml
  format: yaml
  label: handlediq-com Request Service API
  slug: handlediq-com-request-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-request-service-api-openapi.yml
- filename: handlediq-com-verify-record-api-openapi.yml
  format: yaml
  label: handlediq-com Verify Record API
  slug: handlediq-com-verify-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-verify-record-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: handlediq.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 20:58:13 2027 GMT
  host: handlediq.com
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
- cert_expires: Feb 26 20:58:13 2027 GMT
  host: app.handlediq.com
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
name: handlediq-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for handlediq-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: handlediq-com
provider_slug: handlediq-com
slug: handlediq-com-domain-security
source_filename: handlediq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: handlediq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:58:13 2027 GMT\n  hsts: null\n- host: app.handlediq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:58:13 2027 GMT\n  hsts: null\ndomains:\n- domain: handlediq.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/handlediq-com/security/handlediq-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Field Service Management
- Software-as-a-Service
- Home Services
- Scheduling
- Payments
- Artificial Intelligence
---
