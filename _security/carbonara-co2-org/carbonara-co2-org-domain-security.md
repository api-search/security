---
api_specs:
- filename: carbonara-co2-org-calculate-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Calculate API
  slug: carbonara-co2-org-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-calculate-api-openapi.yml
- filename: carbonara-co2-org-factors-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Factors API
  slug: carbonara-co2-org-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-factors-api-openapi.yml
- filename: carbonara-co2-org-healthz-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Healthz API
  slug: carbonara-co2-org-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-healthz-api-openapi.yml
- filename: carbonara-co2-org-places-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Places API
  slug: carbonara-co2-org-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-places-api-openapi.yml
- filename: carbonara-co2-org-recommend-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Recommend API
  slug: carbonara-co2-org-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-recommend-api-openapi.yml
- filename: carbonara-co2-org-report-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Report API
  slug: carbonara-co2-org-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-report-api-openapi.yml
- filename: carbonara-co2-org-scenario-api-openapi.yml
  format: yaml
  label: Carbonara CO2 Scenario API
  slug: carbonara-co2-org-scenario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonara-co2-org/openapi/carbonara-co2-org-scenario-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carbonara-co2.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sootcase.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 11:52:40 2027 GMT
  host: carbonara-co2.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 18:51:29 2027 GMT
  host: sootcase.org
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
name: Carbonara CO2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carbonara CO2, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Carbonara CO2
provider_slug: carbonara-co2-org
slug: carbonara-co2-org-domain-security
source_filename: carbonara-co2-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carbonara-co2.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 11:52:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sootcase.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:51:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: carbonara-co2.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sootcase.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbonara-co2-org/security/carbonara-co2-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sustainability
- Open Source
- Climate Tech
- Software
---
