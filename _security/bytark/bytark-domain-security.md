---
api_specs:
- filename: bytark-live-api-openapi.yml
  format: yaml
  label: ByteArk Live API
  slug: bytark-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bytark/openapi/bytark-live-api-openapi.yml
- filename: bytark-uploads-api-openapi.yml
  format: yaml
  label: ByteArk Uploads API
  slug: bytark-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bytark/openapi/bytark-uploads-api-openapi.yml
- filename: bytark-videos-api-openapi.yml
  format: yaml
  label: ByteArk Videos API
  slug: bytark-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bytark/openapi/bytark-videos-api-openapi.yml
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
  domain: byteark.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 11:01:53 2027 GMT
  host: www.byteark.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 19:02:09 2027 GMT
  host: docs.byteark.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 08:10:31 2027 GMT
  host: stream.byteark.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ByteArk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ByteArk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ByteArk
provider_slug: bytark
slug: bytark-domain-security
source_filename: bytark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.byteark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:01:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.byteark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:02:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: stream.byteark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:10:31 2027 GMT\n  hsts: false\ndomains:\n- domain: byteark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bytark/security/bytark-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Streaming
- Video-on-Demand
- Live Streaming
- CDN
- Object Storage
- Transcoding
- DRM
- Media
---
