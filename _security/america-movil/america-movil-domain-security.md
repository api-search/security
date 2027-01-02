---
api_specs:
- filename: america-movil-check-sim-swap-api-openapi.yml
  format: yaml
  label: América Móvil Check SIM swap API
  slug: america-movil-check-sim-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/america-movil/openapi/america-movil-check-sim-swap-api-openapi.yml
- filename: america-movil-device-locations-api-openapi.yml
  format: yaml
  label: América Móvil Device Locations API
  slug: america-movil-device-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/america-movil/openapi/america-movil-device-locations-api-openapi.yml
- filename: america-movil-location-verification-api-openapi.yml
  format: yaml
  label: América Móvil Location verification API
  slug: america-movil-location-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/america-movil/openapi/america-movil-location-verification-api-openapi.yml
- filename: america-movil-retrieve-sim-swap-date-api-openapi.yml
  format: yaml
  label: América Móvil Retrieve SIM swap date API
  slug: america-movil-retrieve-sim-swap-date-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/america-movil/openapi/america-movil-retrieve-sim-swap-date-api-openapi.yml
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
  domain: americamovil.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: telcel.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 16:13:34 2027 GMT
  host: www.americamovil.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: www.telcel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 10:16:03 2027 GMT
  host: www.claro.com.br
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
name: América Móvil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for América Móvil, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: América Móvil
provider_slug: america-movil
slug: america-movil-domain-security
source_filename: america-movil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.americamovil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:13:34 2027 GMT\n  hsts: false\n- host: www.telcel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\n- host: www.claro.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 10:16:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: americamovil.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: telcel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/america-movil/security/america-movil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Mexico
- Latin America
- Mobile Network Operator
- Network APIs
- CAMARA
- Open Gateway
- SIM Swap
- Identity Verification
- Device Location
- Broadband
- 5G
- Carrier
---
