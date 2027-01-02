---
api_specs:
- filename: smoobu-apartments-api-openapi.yml
  format: yaml
  label: Smoobu Apartments API
  slug: smoobu-apartments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoobu/openapi/smoobu-apartments-api-openapi.yml
- filename: smoobu-guests-api-openapi.yml
  format: yaml
  label: Smoobu Guests API
  slug: smoobu-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoobu/openapi/smoobu-guests-api-openapi.yml
- filename: smoobu-messaging-api-openapi.yml
  format: yaml
  label: Smoobu Messaging API
  slug: smoobu-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoobu/openapi/smoobu-messaging-api-openapi.yml
- filename: smoobu-rates-and-availability-api-openapi.yml
  format: yaml
  label: Smoobu Rates and Availability API
  slug: smoobu-rates-and-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoobu/openapi/smoobu-rates-and-availability-api-openapi.yml
- filename: smoobu-reservations-api-openapi.yml
  format: yaml
  label: Smoobu Reservations API
  slug: smoobu-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoobu/openapi/smoobu-reservations-api-openapi.yml
- filename: smoobu-user-api-openapi.yml
  format: yaml
  label: Smoobu User API
  slug: smoobu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoobu/openapi/smoobu-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: smoobu.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Feb 12 21:33:46 2027 GMT
  host: www.smoobu.com
  hsts: false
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
- cert_expires: Feb 12 21:33:46 2027 GMT
  host: docs.smoobu.com
  hsts: false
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
- cert_expires: Feb 12 21:33:46 2027 GMT
  host: login.smoobu.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smoobu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smoobu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Smoobu
provider_slug: smoobu
slug: smoobu-domain-security
source_filename: smoobu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smoobu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:33:46 2027 GMT\n  hsts: false\n- host: docs.smoobu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:33:46 2027 GMT\n  hsts: false\n- host: login.smoobu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smoobu.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n\
  \  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smoobu/security/smoobu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Vacation Rentals
- Channel Manager
- Property Management
- Short-Term Rental
- Reservations
- Hospitality
---
