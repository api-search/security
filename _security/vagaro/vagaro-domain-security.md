---
api_specs:
- filename: vagaro-appointments-api-openapi.yml
  format: yaml
  label: Vagaro Appointments API
  slug: vagaro-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagaro/openapi/vagaro-appointments-api-openapi.yml
- filename: vagaro-authentication-api-openapi.yml
  format: yaml
  label: Vagaro Authentication API
  slug: vagaro-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagaro/openapi/vagaro-authentication-api-openapi.yml
- filename: vagaro-customers-api-openapi.yml
  format: yaml
  label: Vagaro Customers API
  slug: vagaro-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagaro/openapi/vagaro-customers-api-openapi.yml
- filename: vagaro-employee-management-api-openapi.yml
  format: yaml
  label: Vagaro Employee Management API
  slug: vagaro-employee-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagaro/openapi/vagaro-employee-management-api-openapi.yml
- filename: vagaro-employees-api-openapi.yml
  format: yaml
  label: Vagaro Employees API
  slug: vagaro-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagaro/openapi/vagaro-employees-api-openapi.yml
- filename: vagaro-locations-api-openapi.yml
  format: yaml
  label: Vagaro Locations API
  slug: vagaro-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagaro/openapi/vagaro-locations-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: vagaro.com
  spf: true
hosts:
- cert_expires: Jan 21 16:27:45 2027 GMT
  host: www.vagaro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 10:00:57 2027 GMT
  host: docs.vagaro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 16:27:45 2027 GMT
  host: api.vagaro.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vagaro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vagaro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vagaro
provider_slug: vagaro
slug: vagaro-domain-security
source_filename: vagaro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vagaro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:27:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.vagaro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:00:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vagaro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:27:45 2027 GMT\n  hsts: null\ndomains:\n- domain: vagaro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vagaro/security/vagaro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Salon
- Spa
- Fitness
- Wellness
- Scheduling
- Booking
- Vertical SaaS
---
