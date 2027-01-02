---
api_specs:
- filename: astrology-api-astrocartography-api-openapi.yml
  format: yaml
  label: Astrology API Astrocartography API
  slug: astrology-api-astrocartography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-astrocartography-api-openapi.yml
- filename: astrology-api-face-reading-api-openapi.yml
  format: yaml
  label: Astrology API Face Reading API
  slug: astrology-api-face-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-face-reading-api-openapi.yml
- filename: astrology-api-human-design-api-openapi.yml
  format: yaml
  label: Astrology API Human Design API
  slug: astrology-api-human-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-human-design-api-openapi.yml
- filename: astrology-api-palm-reading-api-openapi.yml
  format: yaml
  label: Astrology API Palm Reading API
  slug: astrology-api-palm-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palm-reading-api-openapi.yml
- filename: astrology-api-palmistry-service-api-api-openapi.yml
  format: yaml
  label: Astrology API Palmistry Service API
  slug: astrology-api-palmistry-service-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palmistry-service-api-api-openapi.yml
- filename: astrology-api-pdf-reports-api-openapi.yml
  format: yaml
  label: Astrology API PDF Reports API
  slug: astrology-api-pdf-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-pdf-reports-api-openapi.yml
- filename: astrology-api-prediction-api-openapi.yml
  format: yaml
  label: Astrology API Prediction API
  slug: astrology-api-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-prediction-api-openapi.yml
- filename: astrology-api-vedic-astrology-api-openapi.yml
  format: yaml
  label: Astrology API Vedic Astrology API
  slug: astrology-api-vedic-astrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-vedic-astrology-api-openapi.yml
- filename: astrology-api-western-astrology-api-openapi.yml
  format: yaml
  label: Astrology API Western Astrology API
  slug: astrology-api-western-astrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-western-astrology-api-openapi.yml
- filename: astrology-api-compatibility-api-openapi.yml
  format: yaml
  label: Astrology API Compatibility API
  slug: astrology-api-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-compatibility-api-openapi.yml
- filename: astrology-api-compatibility-report-api-openapi.yml
  format: yaml
  label: Astrology API Compatibility Report API
  slug: astrology-api-compatibility-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-compatibility-report-api-openapi.yml
- filename: astrology-api-palm-query-api-openapi.yml
  format: yaml
  label: Astrology API Palm Query API
  slug: astrology-api-palm-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palm-query-api-openapi.yml
- filename: astrology-api-palm-report-api-openapi.yml
  format: yaml
  label: Astrology API Palm Report API
  slug: astrology-api-palm-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palm-report-api-openapi.yml
- filename: astrology-api-report-status-api-openapi.yml
  format: yaml
  label: Astrology API Report Status API
  slug: astrology-api-report-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-report-status-api-openapi.yml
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
  domain: astrologyapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 16:58:46 2027 GMT
  host: www.astrologyapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 02:47:17 2027 GMT
  host: astrologyapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 01:23:44 2027 GMT
  host: mcp.astrologyapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Astrology API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astrology API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Astrology API
provider_slug: astrology-api
slug: astrology-api-domain-security
source_filename: astrology-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.astrologyapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:58:46 2027 GMT\n  hsts: false\n- host: astrologyapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:47:17 2027 GMT\n  hsts: false\n- host: mcp.astrologyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:23:44 2027 GMT\n  hsts: null\ndomains:\n- domain: astrologyapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astrology-api/security/astrology-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Astrology
- Horoscopes
- Zodiac
- Vedic Astrology
- Western Astrology
- Kundli
- Panchang
- Numerology
- Tarot
- Palmistry
- Human Design
- Astrocartography
- PDF Reports
- MCP
- Ephemeris
---
