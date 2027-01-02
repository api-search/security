---
api_specs:
- filename: bioflyte-alert-api-openapi.yml
  format: yaml
  label: BioFlyte Alert API
  slug: bioflyte-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-alert-api-openapi.yml
- filename: bioflyte-client-api-openapi.yml
  format: yaml
  label: BioFlyte Client API
  slug: bioflyte-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-client-api-openapi.yml
- filename: bioflyte-files-api-openapi.yml
  format: yaml
  label: BioFlyte Files API
  slug: bioflyte-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-files-api-openapi.yml
- filename: bioflyte-filters-api-openapi.yml
  format: yaml
  label: BioFlyte Filters API
  slug: bioflyte-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-filters-api-openapi.yml
- filename: bioflyte-locations-api-openapi.yml
  format: yaml
  label: BioFlyte Locations API
  slug: bioflyte-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-locations-api-openapi.yml
- filename: bioflyte-organization-api-openapi.yml
  format: yaml
  label: BioFlyte Organization API
  slug: bioflyte-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-organization-api-openapi.yml
- filename: bioflyte-permissions-api-openapi.yml
  format: yaml
  label: BioFlyte Permissions API
  slug: bioflyte-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-permissions-api-openapi.yml
- filename: bioflyte-requesthelp-api-openapi.yml
  format: yaml
  label: BioFlyte Request Help API
  slug: bioflyte-requesthelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-requesthelp-api-openapi.yml
- filename: bioflyte-test-api-openapi.yml
  format: yaml
  label: BioFlyte Test API
  slug: bioflyte-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bioflyte/openapi/bioflyte-test-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bioflyte.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 27 19:05:58 2027 GMT
  host: www.bioflyte.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:58:42 2027 GMT
  host: portal.bioflyte.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BioFlyte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BioFlyte, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BioFlyte
provider_slug: bioflyte
slug: bioflyte-domain-security
source_filename: bioflyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bioflyte.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:05:58 2027 GMT\n  hsts: false\n- host: portal.bioflyte.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:58:42 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: bioflyte.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bioflyte/security/bioflyte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biodefense
- Biothreat Detection
- Mass Spectrometry
- Aerosol Monitoring
- Homeland Security
- Critical Infrastructure
- Public Safety
- Sensors
- Hardware
- Artificial Intelligence
- Content
---
