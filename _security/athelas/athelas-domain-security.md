---
api_specs:
- filename: athelas-auth-api-openapi.yml
  format: yaml
  label: Athelas Auth API
  slug: athelas-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-auth-api-openapi.yml
- filename: athelas-patients-api-openapi.yml
  format: yaml
  label: Athelas Patients API
  slug: athelas-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-patients-api-openapi.yml
- filename: athelas-prescribers-api-openapi.yml
  format: yaml
  label: Athelas Prescribers API
  slug: athelas-prescribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-prescribers-api-openapi.yml
- filename: athelas-sites-api-openapi.yml
  format: yaml
  label: Athelas Sites API
  slug: athelas-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-sites-api-openapi.yml
- filename: athelas-test-types-api-openapi.yml
  format: yaml
  label: Athelas Test Types API
  slug: athelas-test-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-test-types-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: Quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: athelas.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - zoom
hosts:
- cert_expires: Jan 29 14:05:19 2027 GMT
  host: athelas.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:04:45 2027 GMT
  host: docs.athelas.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: onc.api.staging-ehr.athelas.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Athelas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Athelas, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=Quarantine).'
provider_name: Athelas
provider_slug: athelas
slug: athelas-domain-security
source_filename: athelas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: athelas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:05:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.athelas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:04:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: onc.api.staging-ehr.athelas.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: athelas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: Quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/athelas/security/athelas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Remote Patient Monitoring
- Electronic Health Records
- FHIR
- Revenue Cycle Management
- Medical Devices
- SMART on FHIR
- Interoperability
- Artificial Intelligence
---
