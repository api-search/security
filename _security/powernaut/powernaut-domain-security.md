---
api_specs:
- filename: powernaut-authentication-api-openapi.yml
  format: yaml
  label: Powernaut Authentication API
  slug: powernaut-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-authentication-api-openapi.yml
- filename: powernaut-baselining-api-openapi.yml
  format: yaml
  label: Powernaut Baselining API
  slug: powernaut-baselining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-baselining-api-openapi.yml
- filename: powernaut-creating-bids-api-openapi.yml
  format: yaml
  label: Powernaut Creating Bids API
  slug: powernaut-creating-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-creating-bids-api-openapi.yml
- filename: powernaut-events-api-openapi.yml
  format: yaml
  label: Powernaut Events API
  slug: powernaut-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-events-api-openapi.yml
- filename: powernaut-getting-forecasts-api-openapi.yml
  format: yaml
  label: Powernaut Getting Forecasts API
  slug: powernaut-getting-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-getting-forecasts-api-openapi.yml
- filename: powernaut-historical-data-api-openapi.yml
  format: yaml
  label: Powernaut Historical Data API
  slug: powernaut-historical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-historical-data-api-openapi.yml
- filename: powernaut-managing-bids-api-openapi.yml
  format: yaml
  label: Powernaut Managing Bids API
  slug: powernaut-managing-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-managing-bids-api-openapi.yml
- filename: powernaut-markets-api-openapi.yml
  format: yaml
  label: Powernaut Markets API
  slug: powernaut-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-markets-api-openapi.yml
- filename: powernaut-metrics-api-openapi.yml
  format: yaml
  label: Powernaut Metrics API
  slug: powernaut-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-metrics-api-openapi.yml
- filename: powernaut-resources-api-openapi.yml
  format: yaml
  label: Powernaut Resources API
  slug: powernaut-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-resources-api-openapi.yml
- filename: powernaut-sensor-data-api-openapi.yml
  format: yaml
  label: Powernaut Sensor Data API
  slug: powernaut-sensor-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-sensor-data-api-openapi.yml
- filename: powernaut-sites-api-openapi.yml
  format: yaml
  label: Powernaut Sites API
  slug: powernaut-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-sites-api-openapi.yml
- filename: powernaut-uploading-forecasts-api-openapi.yml
  format: yaml
  label: Powernaut Uploading Forecasts API
  slug: powernaut-uploading-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-uploading-forecasts-api-openapi.yml
- filename: powernaut-accepting-bids-api-openapi.yml
  format: yaml
  label: Powernaut Accepting Bids API
  slug: powernaut-accepting-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powernaut/openapi/powernaut-accepting-bids-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: powernaut.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - microsoft
  - openai
hosts:
- cert_expires: Feb 23 16:02:12 2027 GMT
  host: powernaut.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 15:51:39 2027 GMT
  host: docs.powernaut.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 01:39:46 2027 GMT
  host: api.powernaut.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Powernaut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Powernaut, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Powernaut
provider_slug: powernaut
slug: powernaut-domain-security
source_filename: powernaut-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: powernaut.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:02:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.powernaut.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:51:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.powernaut.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 01:39:46 2027 GMT\n  hsts: null\ndomains:\n- domain: powernaut.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/powernaut/security/powernaut-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Energy
- Virtual Power Plant
- Distributed Energy Resources
- Energy Trading
- Flexibility
- Forecasting
- Grid
---
