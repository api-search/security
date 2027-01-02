---
api_specs:
- filename: tuva-health-config-api-openapi.yml
  format: yaml
  label: Tuva Health Config API
  slug: tuva-health-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-config-api-openapi.yml
- filename: tuva-health-data-sources-api-openapi.yml
  format: yaml
  label: Tuva Health Data Sources API
  slug: tuva-health-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-data-sources-api-openapi.yml
- filename: tuva-health-health-check-api-openapi.yml
  format: yaml
  label: Tuva Health Check API
  slug: tuva-health-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-health-check-api-openapi.yml
- filename: tuva-health-matches-api-openapi.yml
  format: yaml
  label: Tuva Health Matches API
  slug: tuva-health-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-matches-api-openapi.yml
- filename: tuva-health-person-records-api-openapi.yml
  format: yaml
  label: Tuva Health Person Records API
  slug: tuva-health-person-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-person-records-api-openapi.yml
- filename: tuva-health-persons-api-openapi.yml
  format: yaml
  label: Tuva Health Persons API
  slug: tuva-health-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-persons-api-openapi.yml
- filename: tuva-health-potential-matches-api-openapi.yml
  format: yaml
  label: Tuva Health Potential Matches API
  slug: tuva-health-potential-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-potential-matches-api-openapi.yml
- filename: tuva-health-users-api-openapi.yml
  format: yaml
  label: Tuva Health Users API
  slug: tuva-health-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-users-api-openapi.yml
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
  domain: tuvahealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thetuvaproject.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 15:03:46 2027 GMT
  host: www.tuvahealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 10:34:33 2027 GMT
  host: thetuvaproject.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tuva Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tuva Health, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Tuva Health
provider_slug: tuva-health
slug: tuva-health-domain-security
source_filename: tuva-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tuvahealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: thetuvaproject.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 10:34:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tuvahealth.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thetuvaproject.com\n  dnssec: false\n  dnssec_validated: false\n \
  \ caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tuva-health/security/tuva-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- United States
- Health Data
- FHIR
- Interoperability
- Data Analytics
- Data Transformation
- Claims
- Open Source
- dbt
- EMPI
- Patient Matching
---
