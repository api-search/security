---
api_specs:
- filename: vitable-health-auth-api-openapi.yml
  format: yaml
  label: Vitable Health Auth API
  slug: vitable-health-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-auth-api-openapi.yml
- filename: vitable-health-carrierapplications-api-openapi.yml
  format: yaml
  label: Vitable Health Carrier Applications API
  slug: vitable-health-carrierapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-carrierapplications-api-openapi.yml
- filename: vitable-health-employees-api-openapi.yml
  format: yaml
  label: Vitable Health Employees API
  slug: vitable-health-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-employees-api-openapi.yml
- filename: vitable-health-employers-api-openapi.yml
  format: yaml
  label: Vitable Health Employers API
  slug: vitable-health-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-employers-api-openapi.yml
- filename: vitable-health-enrollments-api-openapi.yml
  format: yaml
  label: Vitable Health Enrollments API
  slug: vitable-health-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-enrollments-api-openapi.yml
- filename: vitable-health-groups-api-openapi.yml
  format: yaml
  label: Vitable Health Groups API
  slug: vitable-health-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-groups-api-openapi.yml
- filename: vitable-health-healthwallets-api-openapi.yml
  format: yaml
  label: Vitable Health Health Wallets API
  slug: vitable-health-healthwallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-healthwallets-api-openapi.yml
- filename: vitable-health-members-api-openapi.yml
  format: yaml
  label: Vitable Health Members API
  slug: vitable-health-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-members-api-openapi.yml
- filename: vitable-health-organizationdomains-api-openapi.yml
  format: yaml
  label: Vitable Health Organization Domains API
  slug: vitable-health-organizationdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizationdomains-api-openapi.yml
- filename: vitable-health-organizations-api-openapi.yml
  format: yaml
  label: Vitable Health Organizations API
  slug: vitable-health-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizations-api-openapi.yml
- filename: vitable-health-organizationuserinvitations-api-openapi.yml
  format: yaml
  label: Vitable Health Organization User Invitations API
  slug: vitable-health-organizationuserinvitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizationuserinvitations-api-openapi.yml
- filename: vitable-health-plans-api-openapi.yml
  format: yaml
  label: Vitable Health Plans API
  slug: vitable-health-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-plans-api-openapi.yml
- filename: vitable-health-sync-api-openapi.yml
  format: yaml
  label: Vitable Health Sync API
  slug: vitable-health-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-sync-api-openapi.yml
- filename: vitable-health-webhookevents-api-openapi.yml
  format: yaml
  label: Vitable Health Webhook Events API
  slug: vitable-health-webhookevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-webhookevents-api-openapi.yml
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
  domain: vitablehealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 26 04:25:22 2027 GMT
  host: vitablehealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vitable Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitable Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vitable Health
provider_slug: vitable-health
slug: vitable-health-domain-security
source_filename: vitable-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitablehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:25:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vitablehealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitable-health/security/vitable-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health Benefits
- Healthcare
- Embedded Benefits
- ICHRA
- Payroll
- Human Resources
- Insurance
- Webhook
---
