---
api_specs:
- filename: asterwise-com-advanced-api-openapi.yml
  format: yaml
  label: asterwise-com Advanced API
  slug: asterwise-com-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-advanced-api-openapi.yml
- filename: asterwise-com-astro-api-openapi.yml
  format: yaml
  label: asterwise-com Astro API
  slug: asterwise-com-astro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-astro-api-openapi.yml
- filename: asterwise-com-astrology-api-openapi.yml
  format: yaml
  label: asterwise-com Astrology API
  slug: asterwise-com-astrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-astrology-api-openapi.yml
- filename: asterwise-com-crystals-api-openapi.yml
  format: yaml
  label: asterwise-com Crystals API
  slug: asterwise-com-crystals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-crystals-api-openapi.yml
- filename: asterwise-com-dreams-api-openapi.yml
  format: yaml
  label: asterwise-com Dreams API
  slug: asterwise-com-dreams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-dreams-api-openapi.yml
- filename: asterwise-com-horoscope-api-openapi.yml
  format: yaml
  label: asterwise-com Horoscope API
  slug: asterwise-com-horoscope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-horoscope-api-openapi.yml
- filename: asterwise-com-keys-api-openapi.yml
  format: yaml
  label: asterwise-com Keys API
  slug: asterwise-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-keys-api-openapi.yml
- filename: asterwise-com-kp-api-openapi.yml
  format: yaml
  label: asterwise-com KP API
  slug: asterwise-com-kp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-kp-api-openapi.yml
- filename: asterwise-com-lal-kitab-api-openapi.yml
  format: yaml
  label: asterwise-com Lal Kitab API
  slug: asterwise-com-lal-kitab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-lal-kitab-api-openapi.yml
- filename: asterwise-com-numerology-api-openapi.yml
  format: yaml
  label: asterwise-com Numerology API
  slug: asterwise-com-numerology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-numerology-api-openapi.yml
- filename: asterwise-com-prashna-api-openapi.yml
  format: yaml
  label: asterwise-com Prashna API
  slug: asterwise-com-prashna-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-prashna-api-openapi.yml
- filename: asterwise-com-tarot-api-openapi.yml
  format: yaml
  label: asterwise-com Tarot API
  slug: asterwise-com-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-tarot-api-openapi.yml
- filename: asterwise-com-utilities-api-openapi.yml
  format: yaml
  label: asterwise-com Utilities API
  slug: asterwise-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-utilities-api-openapi.yml
- filename: asterwise-com-vedic-reference-api-openapi.yml
  format: yaml
  label: asterwise-com Vedic Reference API
  slug: asterwise-com-vedic-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-vedic-reference-api-openapi.yml
- filename: asterwise-com-western-api-openapi.yml
  format: yaml
  label: asterwise-com Western API
  slug: asterwise-com-western-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-western-api-openapi.yml
- filename: asterwise-com-western-astrology-api-openapi.yml
  format: yaml
  label: asterwise-com Western Astrology API
  slug: asterwise-com-western-astrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterwise-com/openapi/asterwise-com-western-astrology-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: mcp.asterwise.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: asterwise.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 28 08:34:23 2027 GMT
  host: asterwise.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  1 15:05:10 2027 GMT
  host: docs.asterwise.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 28 05:07:27 2027 GMT
  host: api.asterwise.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: asterwise-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for asterwise-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: asterwise-com
provider_slug: asterwise-com
slug: asterwise-com-domain-security
source_filename: asterwise-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: asterwise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:34:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.asterwise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:05:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.asterwise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:07:27 2027 GMT\n  hsts: null\ndomains:\n- domain: asterwise.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n \
  \ txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.asterwise.com\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/asterwise-com/security/asterwise-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Astrology
- Vedic
- Numerology
- Tarot
---
