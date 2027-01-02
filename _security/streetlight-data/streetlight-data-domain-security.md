---
api_specs:
- filename: streetlight-data-analyses-api-openapi.yml
  format: yaml
  label: StreetLight Data Analyses API
  slug: streetlight-data-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-analyses-api-openapi.yml
- filename: streetlight-data-date-ranges-api-openapi.yml
  format: yaml
  label: StreetLight Data Date Ranges API
  slug: streetlight-data-date-ranges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-date-ranges-api-openapi.yml
- filename: streetlight-data-debug-api-openapi.yml
  format: yaml
  label: StreetLight Data Debug API
  slug: streetlight-data-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-debug-api-openapi.yml
- filename: streetlight-data-downloads-api-openapi.yml
  format: yaml
  label: StreetLight Data Downloads API
  slug: streetlight-data-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-downloads-api-openapi.yml
- filename: streetlight-data-geometry-api-openapi.yml
  format: yaml
  label: StreetLight Data Geometry API
  slug: streetlight-data-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-geometry-api-openapi.yml
- filename: streetlight-data-metrics-api-openapi.yml
  format: yaml
  label: StreetLight Data Metrics API
  slug: streetlight-data-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-metrics-api-openapi.yml
- filename: streetlight-data-segment-count-api-openapi.yml
  format: yaml
  label: StreetLight Data Segment Count API
  slug: streetlight-data-segment-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-segment-count-api-openapi.yml
- filename: streetlight-data-tags-api-openapi.yml
  format: yaml
  label: StreetLight Data Tags API
  slug: streetlight-data-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-tags-api-openapi.yml
- filename: streetlight-data-usage-api-openapi.yml
  format: yaml
  label: StreetLight Data Usage API
  slug: streetlight-data-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-usage-api-openapi.yml
- filename: streetlight-data-zones-api-openapi.yml
  format: yaml
  label: StreetLight Data Zones API
  slug: streetlight-data-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: streetlightdata.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb  3 04:42:13 2027 GMT
  host: www.streetlightdata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StreetLight Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StreetLight Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StreetLight Data
provider_slug: streetlight-data
slug: streetlight-data-domain-security
source_filename: streetlight-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.streetlightdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:42:13 2027 GMT\n  hsts: null\ndomains:\n- domain: streetlightdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streetlight-data/security/streetlight-data-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Transportation
- Data
- Analytics
---
