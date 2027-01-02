---
api_specs:
- filename: snapwonders-com-analyse-api-openapi.yml
  format: yaml
  label: snapwonders-com Analyse API
  slug: snapwonders-com-analyse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-analyse-api-openapi.yml
- filename: snapwonders-com-convert-api-openapi.yml
  format: yaml
  label: snapwonders-com Convert API
  slug: snapwonders-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-convert-api-openapi.yml
- filename: snapwonders-com-hide-api-openapi.yml
  format: yaml
  label: snapwonders-com Hide API
  slug: snapwonders-com-hide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-hide-api-openapi.yml
- filename: snapwonders-com-mcp-api-openapi.yml
  format: yaml
  label: snapwonders-com MCP API
  slug: snapwonders-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-mcp-api-openapi.yml
- filename: snapwonders-com-media-upload-direct-api-openapi.yml
  format: yaml
  label: snapwonders-com Media Upload - Direct API
  slug: snapwonders-com-media-upload-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-media-upload-direct-api-openapi.yml
- filename: snapwonders-com-media-upload-tus-resumable-api-openapi.yml
  format: yaml
  label: snapwonders-com Media Upload - TUS Resumable API
  slug: snapwonders-com-media-upload-tus-resumable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-media-upload-tus-resumable-api-openapi.yml
- filename: snapwonders-com-reveal-api-openapi.yml
  format: yaml
  label: snapwonders-com Reveal API
  slug: snapwonders-com-reveal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-reveal-api-openapi.yml
- filename: snapwonders-com-status-api-openapi.yml
  format: yaml
  label: snapwonders-com Status API
  slug: snapwonders-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "snapwonders.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: snapwonders.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  domain: swonderstzr43aczpcwdoyc25vwxngyromja7pyb5sf26ap3v535sxqd.onion
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 17:37:46 2027 GMT
  host: snapwonders.com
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
- host: swonderstzr43aczpcwdoyc25vwxngyromja7pyb5sf26ap3v535sxqd.onion
  https: false
  https_record:
    present: false
- host: 6ymp5jqysizmejdwaqiehcsgjoyb4s7sbgssquishk66drujomka.b32.i2p
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: snapWONDERS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for snapWONDERS, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: snapWONDERS
provider_slug: snapwonders-com
slug: snapwonders-com-domain-security
source_filename: snapwonders-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapwonders.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 17:37:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: swonderstzr43aczpcwdoyc25vwxngyromja7pyb5sf26ap3v535sxqd.onion\n  https_record:\n    present: false\n  https: false\n- host: 6ymp5jqysizmejdwaqiehcsgjoyb4s7sbgssquishk66drujomka.b32.i2p\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: snapwonders.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"snapwonders.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n- domain: swonderstzr43aczpcwdoyc25vwxngyromja7pyb5sf26ap3v535sxqd.onion\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapwonders-com/security/snapwonders-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Forensics
- Steganography
- Media Conversion
- Privacy
- Open Source
---
