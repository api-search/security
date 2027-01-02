---
api_specs:
- filename: airbnb-webhooks-asyncapi.yml
  format: yaml
  label: Airbnb Webhooks API
  slug: webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/airbnb/asyncapi/airbnb-webhooks-asyncapi.yml
- filename: airbnb-bookings-api-openapi.yml
  format: yaml
  label: airbnb Bookings API
  slug: airbnb-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-bookings-api-openapi.yml
- filename: airbnb-calendar-api-openapi.yml
  format: yaml
  label: airbnb Calendar API
  slug: airbnb-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-calendar-api-openapi.yml
- filename: airbnb-experience-messages-api-openapi.yml
  format: yaml
  label: airbnb Experience Messages API
  slug: airbnb-experience-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-experience-messages-api-openapi.yml
- filename: airbnb-experiences-api-openapi.yml
  format: yaml
  label: airbnb Experiences API
  slug: airbnb-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-experiences-api-openapi.yml
- filename: airbnb-listings-api-openapi.yml
  format: yaml
  label: airbnb Listings API
  slug: airbnb-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-listings-api-openapi.yml
- filename: airbnb-messages-api-openapi.yml
  format: yaml
  label: airbnb Messages API
  slug: airbnb-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-messages-api-openapi.yml
- filename: airbnb-photos-api-openapi.yml
  format: yaml
  label: airbnb Photos API
  slug: airbnb-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-photos-api-openapi.yml
- filename: airbnb-reservations-api-openapi.yml
  format: yaml
  label: airbnb Reservations API
  slug: airbnb-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-reservations-api-openapi.yml
- filename: airbnb-reviews-api-openapi.yml
  format: yaml
  label: airbnb Reviews API
  slug: airbnb-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-reviews-api-openapi.yml
- filename: airbnb-schedules-api-openapi.yml
  format: yaml
  label: airbnb Schedules API
  slug: airbnb-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbnb/openapi/airbnb-schedules-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:caa-alerts@airbnb.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airbnb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
  - webex
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:caa-alerts@airbnb.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withairbnb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: www.airbnb.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 14 01:18:32 2027 GMT
  host: developer.withairbnb.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: api.airbnb.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airbnb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airbnb, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Airbnb
provider_slug: airbnb
slug: airbnb-domain-security
source_filename: airbnb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airbnb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.withairbnb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:18:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.airbnb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: airbnb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caa-alerts@airbnb.com\"\
  \n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - webex\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: withairbnb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:caa-alerts@airbnb.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airbnb/security/airbnb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reservations
- Hospitality
- Travel
- Airbnb
- Booking
---
