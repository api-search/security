---
api_specs:
- filename: ecfr-admin-service-api-openapi.yml
  format: yaml
  label: eCFR Admin Service API
  slug: ecfr-admin-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecfr/openapi/ecfr-admin-service-api-openapi.yml
- filename: ecfr-search-service-api-openapi.yml
  format: yaml
  label: eCFR Search Service API
  slug: ecfr-search-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecfr/openapi/ecfr-search-service-api-openapi.yml
- filename: ecfr-versioner-service-api-openapi.yml
  format: yaml
  label: eCFR Versioner Service API
  slug: ecfr-versioner-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecfr/openapi/ecfr-versioner-service-api-openapi.yml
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
  domain: ecfr.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: www.ecfr.gov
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
name: Electronic Code of Federal Regulations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Electronic Code of Federal Regulations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Electronic Code of Federal Regulations
provider_slug: ecfr
slug: ecfr-domain-security
source_filename: ecfr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecfr.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ecfr.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecfr/security/ecfr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Regulations
- Government
- Legal
- Compliance
- Open Data
- United States
---
