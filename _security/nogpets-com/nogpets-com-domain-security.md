---
api_specs:
- filename: nogpets-com-account-api-openapi.yml
  format: yaml
  label: NogPets Account API
  slug: nogpets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-account-api-openapi.yml
- filename: nogpets-com-booking-api-openapi.yml
  format: yaml
  label: NogPets Booking API
  slug: nogpets-com-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-booking-api-openapi.yml
- filename: nogpets-com-business-api-openapi.yml
  format: yaml
  label: NogPets Business API
  slug: nogpets-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-business-api-openapi.yml
- filename: nogpets-com-directory-api-openapi.yml
  format: yaml
  label: NogPets Directory API
  slug: nogpets-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-directory-api-openapi.yml
- filename: nogpets-com-run-api-openapi.yml
  format: yaml
  label: NogPets Run API
  slug: nogpets-com-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-run-api-openapi.yml
- filename: nogpets-com-services-api-openapi.yml
  format: yaml
  label: NogPets Services API
  slug: nogpets-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-services-api-openapi.yml
- filename: nogpets-com-shop-api-openapi.yml
  format: yaml
  label: NogPets Shop API
  slug: nogpets-com-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-shop-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nogpets.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 09:03:14 2027 GMT
  host: nogpets.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 18:41:00 2027 GMT
  host: api.nogpets.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NogPets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NogPets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: NogPets
provider_slug: nogpets-com
slug: nogpets-com-domain-security
source_filename: nogpets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nogpets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:03:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nogpets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:41:00 2027 GMT\n  hsts: null\ndomains:\n- domain: nogpets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nogpets-com/security/nogpets-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Grooming
- Dog Walks
- Pet Sitting
- Pet Services
- WhatsApp Booking
- South Africa
---
