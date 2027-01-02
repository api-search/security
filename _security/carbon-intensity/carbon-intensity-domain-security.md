---
api_specs:
- filename: carbon-intensity-factors-api-openapi.yml
  format: yaml
  label: Carbon Intensity API Factors API
  slug: carbon-intensity-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-intensity/openapi/carbon-intensity-factors-api-openapi.yml
- filename: carbon-intensity-generation-mix-api-openapi.yml
  format: yaml
  label: Carbon Intensity API Generation Mix API
  slug: carbon-intensity-generation-mix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-intensity/openapi/carbon-intensity-generation-mix-api-openapi.yml
- filename: carbon-intensity-national-intensity-api-openapi.yml
  format: yaml
  label: Carbon Intensity API National Intensity API
  slug: carbon-intensity-national-intensity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-intensity/openapi/carbon-intensity-national-intensity-api-openapi.yml
- filename: carbon-intensity-regional-api-openapi.yml
  format: yaml
  label: Carbon Intensity API Regional API
  slug: carbon-intensity-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-intensity/openapi/carbon-intensity-regional-api-openapi.yml
- filename: carbon-intensity-statistics-api-openapi.yml
  format: yaml
  label: Carbon Intensity API Statistics API
  slug: carbon-intensity-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-intensity/openapi/carbon-intensity-statistics-api-openapi.yml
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
  domain: carbonintensity.org.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: carbonintensity.org.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.carbonintensity.org.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Carbon Intensity API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carbon Intensity API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Carbon Intensity API
provider_slug: carbon-intensity
slug: carbon-intensity-domain-security
source_filename: carbon-intensity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carbonintensity.org.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: api.carbonintensity.org.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: carbonintensity.org.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbon-intensity/security/carbon-intensity-domain-security.yml
summary_line: TLSv1.3
tags:
- Carbon Intensity
- Environment
- Energy
- Electricity
- Climate
- Great Britain
- National Grid
---
