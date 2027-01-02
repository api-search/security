---
api_specs:
- filename: mspsoftware-net-categories-api-openapi.yml
  format: yaml
  label: MSP Software Categories API
  slug: mspsoftware-net-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-categories-api-openapi.yml
- filename: mspsoftware-net-compare-api-openapi.yml
  format: yaml
  label: MSP Software Compare API
  slug: mspsoftware-net-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-compare-api-openapi.yml
- filename: mspsoftware-net-msp-software-api-api-openapi.yml
  format: yaml
  label: MSP Software MSP Software API
  slug: mspsoftware-net-msp-software-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-msp-software-api-api-openapi.yml
- filename: mspsoftware-net-posts-api-openapi.yml
  format: yaml
  label: MSP Software Posts API
  slug: mspsoftware-net-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-posts-api-openapi.yml
- filename: mspsoftware-net-recent-api-openapi.yml
  format: yaml
  label: MSP Software Recent API
  slug: mspsoftware-net-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-recent-api-openapi.yml
- filename: mspsoftware-net-software-api-openapi.yml
  format: yaml
  label: MSP Software Software API
  slug: mspsoftware-net-software-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-software-api-openapi.yml
- filename: mspsoftware-net-vendors-api-openapi.yml
  format: yaml
  label: MSP Software Vendors API
  slug: mspsoftware-net-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mspsoftware-net/openapi/mspsoftware-net-vendors-api-openapi.yml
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
  domain: mspsoftware.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 13:10:36 2027 GMT
  host: mspsoftware.net
  hsts: true
  hsts_max_age: 63072000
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
name: MSP Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MSP Software, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MSP Software
provider_slug: mspsoftware-net
slug: mspsoftware-net-domain-security
source_filename: mspsoftware-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mspsoftware.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 13:10:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mspsoftware.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mspsoftware-net/security/mspsoftware-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- MSP
- Software
- Comparison
- Reviews
- OpenAPI
---
