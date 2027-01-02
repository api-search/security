---
api_specs:
- filename: getlandlens-com-colleges-api-openapi.yml
  format: yaml
  label: LandLens Colleges API
  slug: getlandlens-com-colleges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlandlens-com/openapi/getlandlens-com-colleges-api-openapi.yml
- filename: getlandlens-com-landlords-api-openapi.yml
  format: yaml
  label: LandLens Landlords API
  slug: getlandlens-com-landlords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlandlens-com/openapi/getlandlens-com-landlords-api-openapi.yml
- filename: getlandlens-com-properties-api-openapi.yml
  format: yaml
  label: LandLens Properties API
  slug: getlandlens-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlandlens-com/openapi/getlandlens-com-properties-api-openapi.yml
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
  domain: getlandlens.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 04:12:21 2027 GMT
  host: getlandlens.com
  hsts: false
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
- cert_expires: Mar  3 04:08:57 2027 GMT
  host: api.getlandlens.com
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
name: LandLens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LandLens, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LandLens
provider_slug: getlandlens-com
slug: getlandlens-com-domain-security
source_filename: getlandlens-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getlandlens.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:12:21 2027 GMT\n  hsts: false\n- host: api.getlandlens.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:08:57 2027 GMT\n  hsts: null\ndomains:\n- domain: getlandlens.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getlandlens-com/security/getlandlens-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Student Housing
- Data Platform
- Reviews
---
