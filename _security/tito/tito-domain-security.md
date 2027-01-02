---
api_specs:
- filename: tito-account-api-openapi.yml
  format: yaml
  label: Tito Account API
  slug: tito-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-account-api-openapi.yml
- filename: tito-activities-api-openapi.yml
  format: yaml
  label: Tito Activities API
  slug: tito-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-activities-api-openapi.yml
- filename: tito-check-in-lists-api-openapi.yml
  format: yaml
  label: Tito Check-in Lists API
  slug: tito-check-in-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-check-in-lists-api-openapi.yml
- filename: tito-discount-codes-api-openapi.yml
  format: yaml
  label: Tito Discount Codes API
  slug: tito-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-discount-codes-api-openapi.yml
- filename: tito-events-api-openapi.yml
  format: yaml
  label: Tito Events API
  slug: tito-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-events-api-openapi.yml
- filename: tito-refunds-api-openapi.yml
  format: yaml
  label: Tito Refunds API
  slug: tito-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-refunds-api-openapi.yml
- filename: tito-registrations-api-openapi.yml
  format: yaml
  label: Tito Registrations API
  slug: tito-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-registrations-api-openapi.yml
- filename: tito-releases-api-openapi.yml
  format: yaml
  label: Tito Releases API
  slug: tito-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-releases-api-openapi.yml
- filename: tito-tickets-api-openapi.yml
  format: yaml
  label: Tito Tickets API
  slug: tito-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-tickets-api-openapi.yml
- filename: tito-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Tito Webhook Endpoints API
  slug: tito-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-webhook-endpoints-api-openapi.yml
- filename: tito-tito-admin-api-api-openapi.yml
  format: yaml
  label: Tito Admin API
  slug: tito-tito-admin-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tito/openapi/tito-tito-admin-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ti.to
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
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tito.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 20:57:54 2027 GMT
  host: ti.to
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 13:11:26 2027 GMT
  host: api.tito.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tito Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tito, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tito
provider_slug: tito
slug: tito-domain-security
source_filename: tito-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ti.to\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:57:54 2027 GMT\n  hsts: false\n- host: api.tito.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:11:26 2027 GMT\n  hsts: null\ndomains:\n- domain: ti.to\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tito.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tito/security/tito-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Event Ticketing
- Event
- Registration
- Ticketing
- Conferences
- Event Management
- Attendees
- Webhook
- Software-as-a-Service
---
