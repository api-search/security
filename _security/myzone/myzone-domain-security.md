---
api_specs:
- filename: myzone-accounts-api-openapi.yml
  format: yaml
  label: Myzone Accounts API
  slug: myzone-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-accounts-api-openapi.yml
- filename: myzone-biometrics-api-openapi.yml
  format: yaml
  label: Myzone Biometrics API
  slug: myzone-biometrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-biometrics-api-openapi.yml
- filename: myzone-challenges-api-openapi.yml
  format: yaml
  label: Myzone Challenges API
  slug: myzone-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-challenges-api-openapi.yml
- filename: myzone-classes-and-booking-api-openapi.yml
  format: yaml
  label: Myzone Classes And Booking API
  slug: myzone-classes-and-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-classes-and-booking-api-openapi.yml
- filename: myzone-facilities-api-openapi.yml
  format: yaml
  label: Myzone Facilities API
  slug: myzone-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-facilities-api-openapi.yml
- filename: myzone-groups-api-openapi.yml
  format: yaml
  label: Myzone Groups API
  slug: myzone-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-groups-api-openapi.yml
- filename: myzone-moves-api-openapi.yml
  format: yaml
  label: Myzone Moves API
  slug: myzone-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-moves-api-openapi.yml
- filename: myzone-reports-api-openapi.yml
  format: yaml
  label: Myzone Reports API
  slug: myzone-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-reports-api-openapi.yml
- filename: myzone-webhooks-api-openapi.yml
  format: yaml
  label: Myzone Webhooks API
  slug: myzone-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: myzone.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  3 06:32:17 2027 GMT
  host: myzone.org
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
- cert_expires: Feb 10 16:33:24 2027 GMT
  host: docs.myzone.org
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
- cert_expires: Jan 28 18:38:25 2027 GMT
  host: ext-api.myzone.org
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Myzone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Myzone, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Myzone
provider_slug: myzone
slug: myzone-domain-security
source_filename: myzone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myzone.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 06:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.myzone.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:33:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ext-api.myzone.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:38:25 2027 GMT\n  hsts: null\ndomains:\n- domain: myzone.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myzone/security/myzone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Motivation Technology
- Wearables
- Gym Management
- Software-as-a-Service
- Company
---
