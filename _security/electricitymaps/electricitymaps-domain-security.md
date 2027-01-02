---
api_specs:
- filename: electricitymaps-carbon-intensity-api-openapi.yml
  format: yaml
  label: Electricity Maps Carbon Intensity API
  slug: electricitymaps-carbon-intensity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-carbon-intensity-api-openapi.yml
- filename: electricitymaps-forecast-api-openapi.yml
  format: yaml
  label: Electricity Maps Forecast API
  slug: electricitymaps-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-forecast-api-openapi.yml
- filename: electricitymaps-health-api-openapi.yml
  format: yaml
  label: Electricity Maps Health API
  slug: electricitymaps-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-health-api-openapi.yml
- filename: electricitymaps-power-breakdown-api-openapi.yml
  format: yaml
  label: Electricity Maps Power Breakdown API
  slug: electricitymaps-power-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-power-breakdown-api-openapi.yml
- filename: electricitymaps-power-consumption-api-openapi.yml
  format: yaml
  label: Electricity Maps Power Consumption API
  slug: electricitymaps-power-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-power-consumption-api-openapi.yml
- filename: electricitymaps-power-production-api-openapi.yml
  format: yaml
  label: Electricity Maps Power Production API
  slug: electricitymaps-power-production-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-power-production-api-openapi.yml
- filename: electricitymaps-zones-api-openapi.yml
  format: yaml
  label: Electricity Maps Zones API
  slug: electricitymaps-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-zones-api-openapi.yml
- filename: electricitymaps-electricitymix-api-openapi.yml
  format: yaml
  label: Electricity Maps Electricity Mix API
  slug: electricitymaps-electricitymix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-electricitymix-api-openapi.yml
- filename: electricitymaps-gridmetrics-api-openapi.yml
  format: yaml
  label: Electricity Maps Grid Metrics API
  slug: electricitymaps-gridmetrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-gridmetrics-api-openapi.yml
- filename: electricitymaps-pricing-api-openapi.yml
  format: yaml
  label: Electricity Maps Pricing API
  slug: electricitymaps-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-pricing-api-openapi.yml
- filename: electricitymaps-renewables-api-openapi.yml
  format: yaml
  label: Electricity Maps Renewables API
  slug: electricitymaps-renewables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electricitymaps/openapi/electricitymaps-renewables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: electricitymaps.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: electricitymap.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: www.electricitymaps.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 16:24:44 2027 GMT
  host: portal.electricitymaps.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 05:02:29 2027 GMT
  host: api.electricitymap.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Electricity Maps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Electricity Maps, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Electricity Maps
provider_slug: electricitymaps
slug: electricitymaps-domain-security
source_filename: electricitymaps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.electricitymaps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.electricitymaps.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:24:44 2027 GMT\n  hsts: null\n- host: api.electricitymap.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:02:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: electricitymaps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n\
  \  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: electricitymap.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/electricitymaps/security/electricitymaps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Carbon Intensity
- Electricity
- Grid
- Sustainability
- Climate
---
