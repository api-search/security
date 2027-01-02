---
api_specs:
- filename: solum-health-monitoring-api-openapi.yml
  format: yaml
  label: Solum Health Monitoring API
  slug: solum-health-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-monitoring-api-openapi.yml
- filename: solum-health-patient-external-ids-api-openapi.yml
  format: yaml
  label: Solum Health Patient External IDs API
  slug: solum-health-patient-external-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patient-external-ids-api-openapi.yml
- filename: solum-health-patient-policies-api-openapi.yml
  format: yaml
  label: Solum Health Patient Policies API
  slug: solum-health-patient-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patient-policies-api-openapi.yml
- filename: solum-health-patients-api-openapi.yml
  format: yaml
  label: Solum Health Patients API
  slug: solum-health-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patients-api-openapi.yml
- filename: solum-health-specialties-api-openapi.yml
  format: yaml
  label: Solum Health Specialties API
  slug: solum-health-specialties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-specialties-api-openapi.yml
- filename: solum-health-verification-of-benefits-api-openapi.yml
  format: yaml
  label: Solum Health Verification of Benefits API
  slug: solum-health-verification-of-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-verification-of-benefits-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getsolum.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  1 23:49:50 2027 GMT
  host: www.getsolum.com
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
name: Solum Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solum Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Solum Health
provider_slug: solum-health
slug: solum-health-domain-security
source_filename: solum-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getsolum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:49:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getsolum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solum-health/security/solum-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Insurance Verification
- Eligibility
- Prior Authorization
- Revenue Cycle Management
- Patients
- Artificial Intelligence
- Webhook
---
