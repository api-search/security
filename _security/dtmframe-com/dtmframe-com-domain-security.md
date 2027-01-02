---
api_specs:
- filename: dtmframe-com-compare-api-openapi.yml
  format: yaml
  label: DTMFRAME Compare API
  slug: dtmframe-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dtmframe-com/openapi/dtmframe-com-compare-api-openapi.yml
- filename: dtmframe-com-deals-api-openapi.yml
  format: yaml
  label: DTMFRAME Deals API
  slug: dtmframe-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dtmframe-com/openapi/dtmframe-com-deals-api-openapi.yml
- filename: dtmframe-com-products-api-openapi.yml
  format: yaml
  label: DTMFRAME Products API
  slug: dtmframe-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dtmframe-com/openapi/dtmframe-com-products-api-openapi.yml
- filename: dtmframe-com-resolve-api-openapi.yml
  format: yaml
  label: DTMFRAME Resolve API
  slug: dtmframe-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dtmframe-com/openapi/dtmframe-com-resolve-api-openapi.yml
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
  domain: dtmframe.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 02:19:30 2027 GMT
  host: dtmframe.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DTMFRAME Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DTMFRAME, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DTMFRAME
provider_slug: dtmframe-com
slug: dtmframe-com-domain-security
source_filename: dtmframe-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dtmframe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:19:30 2027 GMT\n  hsts: null\ndomains:\n- domain: dtmframe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dtmframe-com/security/dtmframe-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Music
- Price Tracking
- Japanese
- Plugins
---
