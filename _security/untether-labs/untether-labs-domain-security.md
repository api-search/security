---
api_specs:
- filename: untether-labs-appointment-types-api-openapi.yml
  format: yaml
  label: Untether Labs Appointment Types API
  slug: untether-labs-appointment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-appointment-types-api-openapi.yml
- filename: untether-labs-appointments-api-openapi.yml
  format: yaml
  label: Untether Labs Appointments API
  slug: untether-labs-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-appointments-api-openapi.yml
- filename: untether-labs-employment-types-api-openapi.yml
  format: yaml
  label: Untether Labs Employment Types API
  slug: untether-labs-employment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-employment-types-api-openapi.yml
- filename: untether-labs-forecasting-api-openapi.yml
  format: yaml
  label: Untether Labs Forecasting API
  slug: untether-labs-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-forecasting-api-openapi.yml
- filename: untether-labs-providers-api-openapi.yml
  format: yaml
  label: Untether Labs Providers API
  slug: untether-labs-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-providers-api-openapi.yml
- filename: untether-labs-reporting-api-openapi.yml
  format: yaml
  label: Untether Labs Reporting API
  slug: untether-labs-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-reporting-api-openapi.yml
- filename: untether-labs-roles-api-openapi.yml
  format: yaml
  label: Untether Labs Roles API
  slug: untether-labs-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-roles-api-openapi.yml
- filename: untether-labs-settings-api-openapi.yml
  format: yaml
  label: Untether Labs Settings API
  slug: untether-labs-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-settings-api-openapi.yml
- filename: untether-labs-shifts-api-openapi.yml
  format: yaml
  label: Untether Labs Shifts API
  slug: untether-labs-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-shifts-api-openapi.yml
- filename: untether-labs-teams-api-openapi.yml
  format: yaml
  label: Untether Labs Teams API
  slug: untether-labs-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-teams-api-openapi.yml
- filename: untether-labs-time-off-api-openapi.yml
  format: yaml
  label: Untether Labs Time Off API
  slug: untether-labs-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-time-off-api-openapi.yml
- filename: untether-labs-timekeeping-api-openapi.yml
  format: yaml
  label: Untether Labs Timekeeping API
  slug: untether-labs-timekeeping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-timekeeping-api-openapi.yml
- filename: untether-labs-users-api-openapi.yml
  format: yaml
  label: Untether Labs Users API
  slug: untether-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: untetherlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
  - stripe
hosts:
- cert_expires: Jan 30 21:45:32 2027 GMT
  host: untetherlabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Untether Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Untether Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Untether Labs
provider_slug: untether-labs
slug: untether-labs-domain-security
source_filename: untether-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: untetherlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:45:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: untetherlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/untether-labs/security/untether-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Scheduling
- Workforce Management
- Healthcare
- AI Agents
- Forecasting
- Mobile App
- Integration
---
