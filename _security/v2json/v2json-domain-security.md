---
api_specs:
- filename: v2json-catalog-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Catalog API
  slug: v2json-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-catalog-api-openapi.yml
- filename: v2json-decode-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Decode API
  slug: v2json-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-decode-api-openapi.yml
- filename: v2json-encode-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Encode API
  slug: v2json-encode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-encode-api-openapi.yml
- filename: v2json-operations-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Operations API
  slug: v2json-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-operations-api-openapi.yml
- filename: v2json-verify-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Verify API
  slug: v2json-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-verify-api-openapi.yml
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
  domain: skyv2x.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 23:22:50 2027 GMT
  host: v2json.skyv2x.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: V2JSON (SkyV2X) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for V2JSON (SkyV2X), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: V2JSON (SkyV2X)
provider_slug: v2json
slug: v2json-domain-security
source_filename: v2json-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: v2json.skyv2x.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:22:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skyv2x.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/v2json/security/v2json-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- V2X
- C-ITS
- ETSI
- Codec
- Free
- Decoder
- Encoder
- REST API
---
