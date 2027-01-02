---
api_specs:
- filename: opendental-accounts-ledger-api-openapi.yml
  format: yaml
  label: Open Dental Accounts & Ledger API
  slug: opendental-accounts-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-accounts-ledger-api-openapi.yml
- filename: opendental-appointments-api-openapi.yml
  format: yaml
  label: Open Dental Appointments API
  slug: opendental-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-appointments-api-openapi.yml
- filename: opendental-claims-api-openapi.yml
  format: yaml
  label: Open Dental Claims API
  slug: opendental-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-claims-api-openapi.yml
- filename: opendental-documents-api-openapi.yml
  format: yaml
  label: Open Dental Documents API
  slug: opendental-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-documents-api-openapi.yml
- filename: opendental-fees-fee-schedules-api-openapi.yml
  format: yaml
  label: Open Dental Fees & Fee Schedules API
  slug: opendental-fees-fee-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-fees-fee-schedules-api-openapi.yml
- filename: opendental-medications-prescriptions-api-openapi.yml
  format: yaml
  label: Open Dental Medications & Prescriptions API
  slug: opendental-medications-prescriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-medications-prescriptions-api-openapi.yml
- filename: opendental-patients-api-openapi.yml
  format: yaml
  label: Open Dental Patients API
  slug: opendental-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-patients-api-openapi.yml
- filename: opendental-payments-api-openapi.yml
  format: yaml
  label: Open Dental Payments API
  slug: opendental-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-payments-api-openapi.yml
- filename: opendental-procedures-api-openapi.yml
  format: yaml
  label: Open Dental Procedures API
  slug: opendental-procedures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-procedures-api-openapi.yml
- filename: opendental-providers-api-openapi.yml
  format: yaml
  label: Open Dental Providers API
  slug: opendental-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-providers-api-openapi.yml
- filename: opendental-recalls-api-openapi.yml
  format: yaml
  label: Open Dental Recalls API
  slug: opendental-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-recalls-api-openapi.yml
- filename: opendental-referrals-api-openapi.yml
  format: yaml
  label: Open Dental Referrals API
  slug: opendental-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-referrals-api-openapi.yml
- filename: opendental-sheets-api-openapi.yml
  format: yaml
  label: Open Dental Sheets API
  slug: opendental-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendental/openapi/opendental-sheets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opendental.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 20 13:28:25 2027 GMT
  host: www.opendental.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  4 13:21:11 2027 GMT
  host: api.opendental.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Dental Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Dental, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open Dental
provider_slug: opendental
slug: opendental-domain-security
source_filename: opendental-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opendental.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 13:28:25 2027 GMT\n  hsts: false\n- host: api.opendental.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 13:21:11 2027 GMT\n  hsts: false\ndomains:\n- domain: opendental.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opendental/security/opendental-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Dental
- Practice Management
- Healthcare
- Electronic Health Records
- Patient Records
- REST
---
