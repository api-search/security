---
api_specs:
- filename: veterical-com-appointments-api-openapi.yml
  format: yaml
  label: Veterical Appointments API
  slug: veterical-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-appointments-api-openapi.yml
- filename: veterical-com-clients-api-openapi.yml
  format: yaml
  label: Veterical Clients API
  slug: veterical-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-clients-api-openapi.yml
- filename: veterical-com-invoices-api-openapi.yml
  format: yaml
  label: Veterical Invoices API
  slug: veterical-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-invoices-api-openapi.yml
- filename: veterical-com-patients-api-openapi.yml
  format: yaml
  label: Veterical Patients API
  slug: veterical-com-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-patients-api-openapi.yml
- filename: veterical-com-payments-api-openapi.yml
  format: yaml
  label: Veterical Payments API
  slug: veterical-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-payments-api-openapi.yml
- filename: veterical-com-vaccinations-api-openapi.yml
  format: yaml
  label: Veterical Vaccinations API
  slug: veterical-com-vaccinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-vaccinations-api-openapi.yml
- filename: veterical-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Veterical Webhook subscriptions API
  slug: veterical-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-webhook-subscriptions-api-openapi.yml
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
  domain: veterical.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: veterical.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: www.veterical.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: api.veterical.com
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
name: Veterical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veterical, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Veterical
provider_slug: veterical-com
slug: veterical-com-domain-security
source_filename: veterical-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veterical.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: false\n- host: www.veterical.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.veterical.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: veterical.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veterical-com/security/veterical-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Veterinary
- Practice Management
- Software
- Cloud
- Healthcare
---
