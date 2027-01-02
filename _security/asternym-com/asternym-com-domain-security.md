---
api_specs:
- filename: asternym-com-bazi-api-openapi.yml
  format: yaml
  label: AsterNym Bazi API
  slug: asternym-com-bazi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asternym-com/openapi/asternym-com-bazi-api-openapi.yml
- filename: asternym-com-natal-api-openapi.yml
  format: yaml
  label: AsterNym Natal API
  slug: asternym-com-natal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asternym-com/openapi/asternym-com-natal-api-openapi.yml
- filename: asternym-com-numerology-api-openapi.yml
  format: yaml
  label: AsterNym Numerology API
  slug: asternym-com-numerology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asternym-com/openapi/asternym-com-numerology-api-openapi.yml
- filename: asternym-com-reading-api-openapi.yml
  format: yaml
  label: AsterNym Reading API
  slug: asternym-com-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asternym-com/openapi/asternym-com-reading-api-openapi.yml
- filename: asternym-com-zodiac-api-openapi.yml
  format: yaml
  label: AsterNym Zodiac API
  slug: asternym-com-zodiac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asternym-com/openapi/asternym-com-zodiac-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: asternym.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 07:03:52 2027 GMT
  host: asternym.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AsterNym Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AsterNym, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AsterNym
provider_slug: asternym-com
slug: asternym-com-domain-security
source_filename: asternym-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: asternym.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:03:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: asternym.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asternym-com/security/asternym-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Astrology
- BA ZI
- Numerology
- Compatibility
- Birth Chart
---
