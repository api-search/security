---
api_specs:
- filename: sofar-ocean-devices-api-openapi.yml
  format: yaml
  label: Sofar Ocean Devices API
  slug: sofar-ocean-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofar-ocean/openapi/sofar-ocean-devices-api-openapi.yml
- filename: sofar-ocean-smart-mooring-api-openapi.yml
  format: yaml
  label: Sofar Ocean Smart Mooring API
  slug: sofar-ocean-smart-mooring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofar-ocean/openapi/sofar-ocean-smart-mooring-api-openapi.yml
- filename: sofar-ocean-spotter-data-api-openapi.yml
  format: yaml
  label: Sofar Ocean Spotter Data API
  slug: sofar-ocean-spotter-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofar-ocean/openapi/sofar-ocean-spotter-data-api-openapi.yml
- filename: sofar-ocean-wave-spectra-api-openapi.yml
  format: yaml
  label: Sofar Ocean Wave Spectra API
  slug: sofar-ocean-wave-spectra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofar-ocean/openapi/sofar-ocean-wave-spectra-api-openapi.yml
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
  domain: sofarocean.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  7 18:46:33 2027 GMT
  host: www.sofarocean.com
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
- cert_expires: Feb 28 14:20:27 2027 GMT
  host: docs.sofarocean.com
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
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: api.sofarocean.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sofar Ocean Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sofar Ocean, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sofar Ocean
provider_slug: sofar-ocean
slug: sofar-ocean-domain-security
source_filename: sofar-ocean-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sofarocean.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:46:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sofarocean.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:20:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sofarocean.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sofarocean.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sofar-ocean/security/sofar-ocean-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Climate
- Ocean Data
- Weather
- Maritime
- Sensors
- IoT
- Environmental Data
- Wave Data
- Buoys
---
