---
api_specs:
- filename: dododentist-com-appointments-api-openapi.yml
  format: yaml
  label: DodoDentist Appointments API
  slug: dododentist-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-appointments-api-openapi.yml
- filename: dododentist-com-clinics-api-openapi.yml
  format: yaml
  label: DodoDentist Clinics API
  slug: dododentist-com-clinics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-clinics-api-openapi.yml
- filename: dododentist-com-invoices-api-openapi.yml
  format: yaml
  label: DodoDentist Invoices API
  slug: dododentist-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-invoices-api-openapi.yml
- filename: dododentist-com-patients-api-openapi.yml
  format: yaml
  label: DodoDentist Patients API
  slug: dododentist-com-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-patients-api-openapi.yml
- filename: dododentist-com-payments-api-openapi.yml
  format: yaml
  label: DodoDentist Payments API
  slug: dododentist-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-payments-api-openapi.yml
- filename: dododentist-com-treatments-api-openapi.yml
  format: yaml
  label: DodoDentist Treatments API
  slug: dododentist-com-treatments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-treatments-api-openapi.yml
- filename: dododentist-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: DodoDentist Webhook subscriptions API
  slug: dododentist-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dododentist-com/openapi/dododentist-com-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dododentist.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 12 16:29:44 2027 GMT
  host: dododentist.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 16:29:44 2027 GMT
  host: api.dododentist.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DodoDentist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DodoDentist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DodoDentist
provider_slug: dododentist-com
slug: dododentist-com-domain-security
source_filename: dododentist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dododentist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 16:29:44 2027 GMT\n  hsts: false\n- host: api.dododentist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 16:29:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dododentist.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dododentist-com/security/dododentist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dental
- Software
- Software-as-a-Service
- Practice Management
- Healthcare
---
