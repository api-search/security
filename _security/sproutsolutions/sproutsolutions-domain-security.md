---
api_specs:
- filename: sproutsolutions-authorization-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Authorization Service API
  slug: sproutsolutions-authorization-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-authorization-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-employee-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Employee Service API
  slug: sproutsolutions-full-access-api-employee-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-employee-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-hr-general-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Hr General Service API
  slug: sproutsolutions-full-access-api-hr-general-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-hr-general-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-payroll-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Payroll Service API
  slug: sproutsolutions-full-access-api-payroll-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-payroll-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-time-and-attendance-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Time and Attendance Service API
  slug: sproutsolutions-full-access-api-time-and-attendance-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-time-and-attendance-service-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-employee-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Employee Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-employee-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-employee-service-developer-gateway-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-hr-general-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Hr General Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-hr-general-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-hr-general-service-developer-gateway-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-payroll-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Payroll Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-payroll-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-payroll-service-developer-gateway-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-time-and-attendance-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Time and Attendance Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-time-and-attendance-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-time-and-attendance-service-developer-gateway-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sprout.ph
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: Feb 19 12:15:58 2027 GMT
  host: sprout.ph
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sprout Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sprout Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sprout Solutions
provider_slug: sproutsolutions
slug: sproutsolutions-domain-security
source_filename: sproutsolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sprout.ph\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:15:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sprout.ph\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sproutsolutions/security/sproutsolutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Human Resources
- Payroll
- Embedded Finance
- Philippines
- Workforce Management
---
