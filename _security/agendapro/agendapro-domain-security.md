---
api_specs:
- filename: agendapro-available-slots-api-openapi.yml
  format: yaml
  label: AgendaPro Available Slots API
  slug: agendapro-available-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-available-slots-api-openapi.yml
- filename: agendapro-bookings-api-openapi.yml
  format: yaml
  label: AgendaPro Bookings API
  slug: agendapro-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-bookings-api-openapi.yml
- filename: agendapro-carts-api-openapi.yml
  format: yaml
  label: AgendaPro Carts API
  slug: agendapro-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-carts-api-openapi.yml
- filename: agendapro-clients-api-openapi.yml
  format: yaml
  label: AgendaPro Clients API
  slug: agendapro-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-clients-api-openapi.yml
- filename: agendapro-custom-attributes-api-openapi.yml
  format: yaml
  label: AgendaPro Custom Attributes API
  slug: agendapro-custom-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-custom-attributes-api-openapi.yml
- filename: agendapro-locations-api-openapi.yml
  format: yaml
  label: AgendaPro Locations API
  slug: agendapro-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-locations-api-openapi.yml
- filename: agendapro-payment-requests-api-openapi.yml
  format: yaml
  label: AgendaPro Payment Requests API
  slug: agendapro-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-payment-requests-api-openapi.yml
- filename: agendapro-providers-api-openapi.yml
  format: yaml
  label: AgendaPro Providers API
  slug: agendapro-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-providers-api-openapi.yml
- filename: agendapro-sales-api-openapi.yml
  format: yaml
  label: AgendaPro Sales API
  slug: agendapro-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-sales-api-openapi.yml
- filename: agendapro-services-api-openapi.yml
  format: yaml
  label: AgendaPro Services API
  slug: agendapro-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agendapro/openapi/agendapro-services-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: agendapro.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Feb 21 08:58:36 2027 GMT
  host: agendapro.com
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
- cert_expires: Feb 10 10:47:12 2027 GMT
  host: developers.agendapro.com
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
- cert_expires: Jun 22 01:12:12 2027 GMT
  host: connect.agendapro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AgendaPro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgendaPro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AgendaPro
provider_slug: agendapro
slug: agendapro-domain-security
source_filename: agendapro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agendapro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:58:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.agendapro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:47:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: connect.agendapro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 01:12:12 2027 GMT\n  hsts: null\ndomains:\n- domain: agendapro.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agendapro/security/agendapro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Appointment Scheduling
- Booking
- Salon Software
- Spa and Wellness
- Point-of-Sale
- Clinic Management
- CRM
- Payments
- Webhook
- Vertical SaaS
- Latin America
- Small Business
- Scheduling
---
