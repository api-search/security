---
api_specs:
- filename: united-states-department-of-agriculture-data-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Data API
  slug: united-states-department-of-agriculture-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-data-api-openapi.yml
- filename: united-states-department-of-agriculture-foods-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Foods API
  slug: united-states-department-of-agriculture-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-foods-api-openapi.yml
- filename: united-states-department-of-agriculture-forecasts-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Forecasts API
  slug: united-states-department-of-agriculture-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-forecasts-api-openapi.yml
- filename: united-states-department-of-agriculture-metadata-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Metadata API
  slug: united-states-department-of-agriculture-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-metadata-api-openapi.yml
- filename: united-states-department-of-agriculture-nutrients-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Nutrients API
  slug: united-states-department-of-agriculture-nutrients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-nutrients-api-openapi.yml
- filename: united-states-department-of-agriculture-stations-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Stations API
  slug: united-states-department-of-agriculture-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-stations-api-openapi.yml
- filename: united-states-department-of-agriculture-statistics-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Statistics API
  slug: united-states-department-of-agriculture-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-statistics-api-openapi.yml
- filename: united-states-department-of-agriculture-survey-data-api-openapi.yml
  format: yaml
  label: United States Department of Agriculture Survey Data API
  slug: united-states-department-of-agriculture-survey-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-department-of-agriculture/openapi/united-states-department-of-agriculture-survey-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "identrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:icam_as_notify@ocio.usda.gov"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usda.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: fdc.nal.usda.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 20 23:59:59 2027 GMT
  host: wcc.sc.egov.usda.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 27 01:28:12 2027 GMT
  host: api.nal.usda.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: United States Department of Agriculture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United States Department of Agriculture, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: United States Department of Agriculture
provider_slug: united-states-department-of-agriculture
slug: united-states-department-of-agriculture-domain-security
source_filename: united-states-department-of-agriculture-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fdc.nal.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wcc.sc.egov.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 20 23:59:59 2027 GMT\n  hsts: false\n- host: api.nal.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:28:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usda.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"identrust.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:icam_as_notify@ocio.usda.gov\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n\
  \  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-states-department-of-agriculture/security/united-states-department-of-agriculture-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Agriculture
- Food Safety
- Nutrition
- Rural Development
- Climate
---
