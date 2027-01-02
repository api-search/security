---
api_specs:
- filename: agency-for-toxic-substances-and-disease-registry-exposure-investigations-api-openapi.yml
  format: yaml
  label: Agency for Toxic Substances and Disease Registry Exposure Investigations API
  slug: agency-for-toxic-substances-and-disease-registry-exposure-investigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agency-for-toxic-substances-and-disease-registry/openapi/agency-for-toxic-substances-and-disease-registry-exposure-investigations-api-openapi.yml
- filename: agency-for-toxic-substances-and-disease-registry-minimum-risk-levels-api-openapi.yml
  format: yaml
  label: Agency for Toxic Substances and Disease Registry Minimum Risk Levels API
  slug: agency-for-toxic-substances-and-disease-registry-minimum-risk-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agency-for-toxic-substances-and-disease-registry/openapi/agency-for-toxic-substances-and-disease-registry-minimum-risk-levels-api-openapi.yml
- filename: agency-for-toxic-substances-and-disease-registry-substance-priority-list-api-openapi.yml
  format: yaml
  label: Agency for Toxic Substances and Disease Registry Substance Priority List API
  slug: agency-for-toxic-substances-and-disease-registry-substance-priority-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agency-for-toxic-substances-and-disease-registry/openapi/agency-for-toxic-substances-and-disease-registry-substance-priority-list-api-openapi.yml
- filename: agency-for-toxic-substances-and-disease-registry-toxicological-profiles-api-openapi.yml
  format: yaml
  label: Agency for Toxic Substances and Disease Registry Toxicological Profiles API
  slug: agency-for-toxic-substances-and-disease-registry-toxicological-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agency-for-toxic-substances-and-disease-registry/openapi/agency-for-toxic-substances-and-disease-registry-toxicological-profiles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: cdc.gov
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: www.atsdr.cdc.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: data.cdc.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Agency for Toxic Substances and Disease Registry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agency for Toxic Substances and Disease Registry, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Agency for Toxic Substances and Disease Registry
provider_slug: agency-for-toxic-substances-and-disease-registry
slug: agency-for-toxic-substances-and-disease-registry-domain-security
source_filename: agency-for-toxic-substances-and-disease-registry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atsdr.cdc.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.cdc.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cdc.gov\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agency-for-toxic-substances-and-disease-registry/security/agency-for-toxic-substances-and-disease-registry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Diseases
- Federal Government
- Public Health
- Toxic Substances
- Environmental Health
- Hazardous Materials
---
