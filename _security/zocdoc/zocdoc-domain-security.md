---
api_specs:
- filename: zocdoc-appointments-api-openapi.yml
  format: yaml
  label: Zocdoc Appointments API
  slug: zocdoc-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-appointments-api-openapi.yml
- filename: zocdoc-calendar-integration-timeslots-api-openapi.yml
  format: yaml
  label: Zocdoc Calendar Integration Timeslots API
  slug: zocdoc-calendar-integration-timeslots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-calendar-integration-timeslots-api-openapi.yml
- filename: zocdoc-credentials-api-openapi.yml
  format: yaml
  label: Zocdoc Credentials API
  slug: zocdoc-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-credentials-api-openapi.yml
- filename: zocdoc-facilities-api-openapi.yml
  format: yaml
  label: Zocdoc Facilities API
  slug: zocdoc-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-facilities-api-openapi.yml
- filename: zocdoc-insurance-reference-api-openapi.yml
  format: yaml
  label: Zocdoc Insurance Reference API
  slug: zocdoc-insurance-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-insurance-reference-api-openapi.yml
- filename: zocdoc-provider-locations-api-openapi.yml
  format: yaml
  label: Zocdoc Provider Locations API
  slug: zocdoc-provider-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-provider-locations-api-openapi.yml
- filename: zocdoc-providers-api-openapi.yml
  format: yaml
  label: Zocdoc Providers API
  slug: zocdoc-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-providers-api-openapi.yml
- filename: zocdoc-reference-api-openapi.yml
  format: yaml
  label: Zocdoc Reference API
  slug: zocdoc-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-reference-api-openapi.yml
- filename: zocdoc-schedulable-entities-api-openapi.yml
  format: yaml
  label: Zocdoc Schedulable Entities API
  slug: zocdoc-schedulable-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-schedulable-entities-api-openapi.yml
- filename: zocdoc-webhook-api-openapi.yml
  format: yaml
  label: Zocdoc Webhook API
  slug: zocdoc-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-webhook-api-openapi.yml
- filename: zocdoc-reviews-api-openapi.yml
  format: yaml
  label: Zocdoc Reviews API
  slug: zocdoc-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-reviews-api-openapi.yml
- filename: zocdoc-specialties-api-openapi.yml
  format: yaml
  label: Zocdoc Specialties API
  slug: zocdoc-specialties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-specialties-api-openapi.yml
- filename: zocdoc-visit-reasons-api-openapi.yml
  format: yaml
  label: Zocdoc Visit Reasons API
  slug: zocdoc-visit-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocdoc/openapi/zocdoc-visit-reasons-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:action-informationsecurity@zocdoc.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zocdoc.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - miro
  - openai
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.zocdoc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 21:57:03 2027 GMT
  host: api-docs.zocdoc.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api-developer.zocdoc.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zocdoc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zocdoc, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zocdoc
provider_slug: zocdoc
slug: zocdoc-domain-security
source_filename: zocdoc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zocdoc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: api-docs.zocdoc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:57:03 2027 GMT\n  hsts: false\n- host: api-developer.zocdoc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zocdoc.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:action-informationsecurity@zocdoc.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n\
  \  - miro\n  - openai\n  - postman\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zocdoc/security/zocdoc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Appointments
- Booking
- Providers
- Insurance
- Telehealth
- Scheduling
---
