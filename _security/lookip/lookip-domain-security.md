---
api_specs:
- filename: lookip-asn-api-openapi.yml
  format: yaml
  label: Lookip ASN API
  slug: lookip-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookip/openapi/lookip-asn-api-openapi.yml
- filename: lookip-batch-api-openapi.yml
  format: yaml
  label: Lookip Batch API
  slug: lookip-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookip/openapi/lookip-batch-api-openapi.yml
- filename: lookip-lookup-api-openapi.yml
  format: yaml
  label: Lookip Lookup API
  slug: lookip-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookip/openapi/lookip-lookup-api-openapi.yml
- filename: lookip-service-api-openapi.yml
  format: yaml
  label: Lookip Service API
  slug: lookip-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookip/openapi/lookip-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lookip.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 19:02:20 2027 GMT
  host: lookip.io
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
- cert_expires: Feb  1 19:02:20 2027 GMT
  host: api.lookip.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lookip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lookip, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Lookip
provider_slug: lookip
slug: lookip-domain-security
source_filename: lookip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lookip.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:02:20 2027 GMT\n  hsts: null\n- host: api.lookip.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:02:20 2027 GMT\n  hsts: null\ndomains:\n- domain: lookip.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lookip/security/lookip-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- IP Lookup
- Geolocation
- ASN
- Proxy Detection
---
