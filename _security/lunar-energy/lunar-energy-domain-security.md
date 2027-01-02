---
api_specs:
- filename: lunar-energy-devices-api-openapi.yml
  format: yaml
  label: Lunar Energy Devices API
  slug: lunar-energy-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-devices-api-openapi.yml
- filename: lunar-energy-diff-requests-api-openapi.yml
  format: yaml
  label: Lunar Energy Diff Requests API
  slug: lunar-energy-diff-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-diff-requests-api-openapi.yml
- filename: lunar-energy-dynamic-tariffs-api-openapi.yml
  format: yaml
  label: Lunar Energy Dynamic Tariffs API
  slug: lunar-energy-dynamic-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-dynamic-tariffs-api-openapi.yml
- filename: lunar-energy-flex-dispatches-api-openapi.yml
  format: yaml
  label: Lunar Energy Flex Dispatches API
  slug: lunar-energy-flex-dispatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-flex-dispatches-api-openapi.yml
- filename: lunar-energy-flex-events-api-openapi.yml
  format: yaml
  label: Lunar Energy Flex Events API
  slug: lunar-energy-flex-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-flex-events-api-openapi.yml
- filename: lunar-energy-flex-groups-api-openapi.yml
  format: yaml
  label: Lunar Energy Flex Groups API
  slug: lunar-energy-flex-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-flex-groups-api-openapi.yml
- filename: lunar-energy-operation-mode-api-openapi.yml
  format: yaml
  label: Lunar Energy Operation Mode API
  slug: lunar-energy-operation-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-operation-mode-api-openapi.yml
- filename: lunar-energy-periodical-tariffs-api-openapi.yml
  format: yaml
  label: Lunar Energy Periodical Tariffs API
  slug: lunar-energy-periodical-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-periodical-tariffs-api-openapi.yml
- filename: lunar-energy-plans-api-openapi.yml
  format: yaml
  label: Lunar Energy Plans API
  slug: lunar-energy-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-plans-api-openapi.yml
- filename: lunar-energy-prognoses-api-openapi.yml
  format: yaml
  label: Lunar Energy Prognoses API
  slug: lunar-energy-prognoses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-prognoses-api-openapi.yml
- filename: lunar-energy-sites-api-openapi.yml
  format: yaml
  label: Lunar Energy Sites API
  slug: lunar-energy-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-sites-api-openapi.yml
- filename: lunar-energy-telemetry-api-openapi.yml
  format: yaml
  label: Lunar Energy Telemetry API
  slug: lunar-energy-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-telemetry-api-openapi.yml
- filename: lunar-energy-visits-api-openapi.yml
  format: yaml
  label: Lunar Energy Visits API
  slug: lunar-energy-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar-energy/openapi/lunar-energy-visits-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lunarenergy.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gridshare.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 18:21:06 2027 GMT
  host: www.lunarenergy.com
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
- cert_expires: Mar  7 23:17:32 2027 GMT
  host: www.gridshare.com
  hsts: false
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
- cert_expires: Mar  6 10:48:58 2027 GMT
  host: developers.gridshare.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lunar Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lunar Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Lunar Energy
provider_slug: lunar-energy
slug: lunar-energy-domain-security
source_filename: lunar-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lunarenergy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:21:06 2027 GMT\n  hsts: false\n- host: www.gridshare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:17:32 2027 GMT\n  hsts: false\n- host: developers.gridshare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:48:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lunarenergy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gridshare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lunar-energy/security/lunar-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Home Battery
- Solar
- Virtual Power Plant
- DERMS
- Distributed Energy Resources
- Grid Services
- Demand Response
- Storage
- Inverters
- Smart Home
- Energy Management
- Tariffs
- Telemetry
- VPP
- Flex Events
- Energy Storage
---
