---
api_specs:
- filename: verdigris-technologies-control-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Control API
  slug: verdigris-technologies-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-control-api-openapi.yml
- filename: verdigris-technologies-current-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Current API
  slug: verdigris-technologies-current-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-current-api-openapi.yml
- filename: verdigris-technologies-energy-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Energy API
  slug: verdigris-technologies-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-energy-api-openapi.yml
- filename: verdigris-technologies-events-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Events API
  slug: verdigris-technologies-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-events-api-openapi.yml
- filename: verdigris-technologies-forecast-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Forecast API
  slug: verdigris-technologies-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-forecast-api-openapi.yml
- filename: verdigris-technologies-power-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Power API
  slug: verdigris-technologies-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-power-api-openapi.yml
- filename: verdigris-technologies-power-factor-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Power Factor API
  slug: verdigris-technologies-power-factor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-power-factor-api-openapi.yml
- filename: verdigris-technologies-total-harmonic-distortion-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Total Harmonic Distortion API
  slug: verdigris-technologies-total-harmonic-distortion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-total-harmonic-distortion-api-openapi.yml
- filename: verdigris-technologies-voltage-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Voltage API
  slug: verdigris-technologies-voltage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-voltage-api-openapi.yml
- filename: verdigris-technologies-weather-api-openapi.yml
  format: yaml
  label: Verdigris Technologies Weather API
  slug: verdigris-technologies-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdigris-technologies/openapi/verdigris-technologies-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verdigris.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 01:36:44 2027 GMT
  host: www.verdigris.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 16:11:48 2027 GMT
  host: docs.verdigris.co
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  1 18:32:59 2027 GMT
  host: api.verdigris.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Verdigris Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verdigris Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Verdigris Technologies
provider_slug: verdigris-technologies
slug: verdigris-technologies-domain-security
source_filename: verdigris-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.verdigris.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.verdigris.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:11:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.verdigris.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:32:59 2027 GMT\n  hsts: null\ndomains:\n- domain: verdigris.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verdigris-technologies/security/verdigris-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy
- Energy Management
- Building Automation
- Smart Buildings
- IoT
- Sustainability
- Power Monitoring
- Time Series
- Analytics
- Electricity
---
