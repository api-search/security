---
api_specs:
- filename: met-office-capabilities-api-openapi.yml
  format: yaml
  label: Met Office Capabilities API
  slug: met-office-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-capabilities-api-openapi.yml
- filename: met-office-collection-metadata-api-openapi.yml
  format: yaml
  label: Met Office Collection Metadata API
  slug: met-office-collection-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-collection-metadata-api-openapi.yml
- filename: met-office-instance-data-api-openapi.yml
  format: yaml
  label: Met Office Instance Data API
  slug: met-office-instance-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-instance-data-api-openapi.yml
- filename: met-office-instance-metadata-api-openapi.yml
  format: yaml
  label: Met Office Instance Metadata API
  slug: met-office-instance-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-instance-metadata-api-openapi.yml
- filename: met-office-met-office-land-observations-public-api-api-openapi.yml
  format: yaml
  label: Met Office Met Office Land Observations Public API
  slug: met-office-met-office-land-observations-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-met-office-land-observations-public-api-api-openapi.yml
- filename: met-office-nearest-api-openapi.yml
  format: yaml
  label: Met Office Nearest API
  slug: met-office-nearest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-nearest-api-openapi.yml
- filename: met-office-objects-api-openapi.yml
  format: yaml
  label: Met Office Objects API
  slug: met-office-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-objects-api-openapi.yml
- filename: met-office-orders-api-openapi.yml
  format: yaml
  label: Met Office Orders API
  slug: met-office-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-orders-api-openapi.yml
- filename: met-office-point-api-openapi.yml
  format: yaml
  label: Met Office Point API
  slug: met-office-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-point-api-openapi.yml
- filename: met-office-runs-api-openapi.yml
  format: yaml
  label: Met Office Runs API
  slug: met-office-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/met-office/openapi/met-office-runs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: metoffice.gov.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: metoffice.gov.uk
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: datahub.metoffice.gov.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 25 23:59:59 2027 GMT
  host: data.hub.api.metoffice.gov.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Met Office Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Met Office, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Met Office
provider_slug: met-office
slug: met-office-domain-security
source_filename: met-office-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metoffice.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: datahub.metoffice.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\n- host: data.hub.api.metoffice.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 25 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: metoffice.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/met-office/security/met-office-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Weather
- Climate
- Forecast
- Meteorology
- Government
- Open Data
- United Kingdom
---
