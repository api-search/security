---
api_specs:
- filename: office-of-the-federal-register-agencies-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Agencies API
  slug: office-of-the-federal-register-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-agencies-api-openapi.yml
- filename: office-of-the-federal-register-documents-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Documents API
  slug: office-of-the-federal-register-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-documents-api-openapi.yml
- filename: office-of-the-federal-register-documents-json-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Documents.json API
  slug: office-of-the-federal-register-documents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-documents-json-api-openapi.yml
- filename: office-of-the-federal-register-images-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Images API
  slug: office-of-the-federal-register-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-images-api-openapi.yml
- filename: office-of-the-federal-register-issues-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Issues API
  slug: office-of-the-federal-register-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-issues-api-openapi.yml
- filename: office-of-the-federal-register-public-inspection-documents-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Public Inspection Documents API
  slug: office-of-the-federal-register-public-inspection-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-public-inspection-documents-api-openapi.yml
- filename: office-of-the-federal-register-public-inspection-documents-json-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Public Inspection Documents.json API
  slug: office-of-the-federal-register-public-inspection-documents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-public-inspection-documents-json-api-openapi.yml
- filename: office-of-the-federal-register-suggested-searches-api-openapi.yml
  format: yaml
  label: Office of the Federal Register Suggested Searches API
  slug: office-of-the-federal-register-suggested-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-of-the-federal-register/openapi/office-of-the-federal-register-suggested-searches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: federalregister.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.federalregister.gov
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
name: Office of the Federal Register Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Office of the Federal Register, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Office of the Federal Register
provider_slug: office-of-the-federal-register
slug: office-of-the-federal-register-domain-security
source_filename: office-of-the-federal-register-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.federalregister.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: federalregister.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/office-of-the-federal-register/security/office-of-the-federal-register-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Regulations
- Federal Register
- Executive Orders
---
