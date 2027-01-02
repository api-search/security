---
api_specs:
- filename: california-attorney-general-content-api-openapi.yml
  format: yaml
  label: California Attorney General Content API
  slug: california-attorney-general-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-content-api-openapi.yml
- filename: california-attorney-general-discovery-api-openapi.yml
  format: yaml
  label: California Attorney General Discovery API
  slug: california-attorney-general-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-discovery-api-openapi.yml
- filename: california-attorney-general-feedback-api-openapi.yml
  format: yaml
  label: California Attorney General Feedback API
  slug: california-attorney-general-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-feedback-api-openapi.yml
- filename: california-attorney-general-files-api-openapi.yml
  format: yaml
  label: California Attorney General Files API
  slug: california-attorney-general-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-files-api-openapi.yml
- filename: california-attorney-general-paragraphs-api-openapi.yml
  format: yaml
  label: California Attorney General Paragraphs API
  slug: california-attorney-general-paragraphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-paragraphs-api-openapi.yml
- filename: california-attorney-general-site-configuration-api-openapi.yml
  format: yaml
  label: California Attorney General Site Configuration API
  slug: california-attorney-general-site-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-site-configuration-api-openapi.yml
- filename: california-attorney-general-taxonomies-api-openapi.yml
  format: yaml
  label: California Attorney General Taxonomies API
  slug: california-attorney-general-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-attorney-general/openapi/california-attorney-general-taxonomies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ca.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: oag.ca.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: openjustice.doj.ca.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: data-openjustice.doj.ca.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: California Attorney General Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for California Attorney General, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: California Attorney General
provider_slug: california-attorney-general
slug: california-attorney-general-domain-security
source_filename: california-attorney-general-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oag.ca.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: false\n- host: openjustice.doj.ca.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: false\n- host: data-openjustice.doj.ca.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ca.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/california-attorney-general/security/california-attorney-general-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- State Government
- California
- Criminal Justice
- Open Data
- Law Enforcement
- Crime Statistics
- Government Data
- JSON:API
- Public Records
- Attorney General
---
