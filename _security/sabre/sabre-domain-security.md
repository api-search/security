---
api_specs:
- filename: sabre-air-shopping-api-openapi.yml
  format: yaml
  label: Sabre Air Shopping API
  slug: sabre-air-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabre/openapi/sabre-air-shopping-api-openapi.yml
- filename: sabre-authentication-api-openapi.yml
  format: yaml
  label: Sabre Authentication API
  slug: sabre-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabre/openapi/sabre-authentication-api-openapi.yml
- filename: sabre-hotel-booking-api-openapi.yml
  format: yaml
  label: Sabre Hotel Booking API
  slug: sabre-hotel-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabre/openapi/sabre-hotel-booking-api-openapi.yml
- filename: sabre-hotel-search-api-openapi.yml
  format: yaml
  label: Sabre Hotel Search API
  slug: sabre-hotel-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabre/openapi/sabre-hotel-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:administrative.contact@sabre.com"
  - 0 issuewild "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sabre.com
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
  - globalsign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Feb  2 16:26:59 2027 GMT
  host: developer.sabre.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 16:26:59 2027 GMT
  host: www.sabre.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 20:20:10 2027 GMT
  host: files.developer.sabre.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sabre Corporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sabre Corporation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sabre Corporation
provider_slug: sabre
slug: sabre-domain-security
source_filename: sabre-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.sabre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:26:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.sabre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:26:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: files.developer.sabre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:20:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sabre.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:administrative.contact@sabre.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n \
  \ spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sabre/security/sabre-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- GDS
- Airlines
- Hotels
- Car Rental
- Booking
---
