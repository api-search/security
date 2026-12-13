---
api_specs:
- filename: servicefusion-calendar-tasks-api-openapi.yml
  format: yaml
  label: Service Fusion Calendar Tasks API
  slug: servicefusion-calendar-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-calendar-tasks-api-openapi.yml
- filename: servicefusion-contacts-api-openapi.yml
  format: yaml
  label: Service Fusion Contacts API
  slug: servicefusion-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-contacts-api-openapi.yml
- filename: servicefusion-customers-api-openapi.yml
  format: yaml
  label: Service Fusion Customers API
  slug: servicefusion-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-customers-api-openapi.yml
- filename: servicefusion-estimates-api-openapi.yml
  format: yaml
  label: Service Fusion Estimates API
  slug: servicefusion-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-estimates-api-openapi.yml
- filename: servicefusion-invoices-api-openapi.yml
  format: yaml
  label: Service Fusion Invoices API
  slug: servicefusion-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-invoices-api-openapi.yml
- filename: servicefusion-jobs-api-openapi.yml
  format: yaml
  label: Service Fusion Jobs API
  slug: servicefusion-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-jobs-api-openapi.yml
- filename: servicefusion-payments-api-openapi.yml
  format: yaml
  label: Service Fusion Payments API
  slug: servicefusion-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-payments-api-openapi.yml
- filename: servicefusion-products-and-services-api-openapi.yml
  format: yaml
  label: Service Fusion Products and Services API
  slug: servicefusion-products-and-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-products-and-services-api-openapi.yml
- filename: servicefusion-techs-and-users-api-openapi.yml
  format: yaml
  label: Service Fusion Techs and Users API
  slug: servicefusion-techs-and-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicefusion/openapi/servicefusion-techs-and-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: servicefusion.com
  spf: true
hosts:
- cert_expires: Feb  8 23:44:34 2027 GMT
  host: www.servicefusion.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: docs.servicefusion.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: api.servicefusion.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Service Fusion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Service Fusion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Service Fusion
provider_slug: servicefusion
slug: servicefusion-domain-security
source_filename: servicefusion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.servicefusion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:44:34 2027 GMT\n  hsts: false\n- host: docs.servicefusion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.servicefusion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: servicefusion.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/servicefusion/security/servicefusion-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Field Service Management
- Home Services
- Contractors
- Scheduling
- Dispatch
- Invoicing
---
