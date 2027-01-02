---
api_specs:
- filename: shiply-now-auth-api-openapi.yml
  format: yaml
  label: Shiply Auth API
  slug: shiply-now-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-auth-api-openapi.yml
- filename: shiply-now-custom-domains-api-openapi.yml
  format: yaml
  label: Shiply Custom Domains API
  slug: shiply-now-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-custom-domains-api-openapi.yml
- filename: shiply-now-domains-api-openapi.yml
  format: yaml
  label: Shiply Domains API
  slug: shiply-now-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-domains-api-openapi.yml
- filename: shiply-now-publish-api-openapi.yml
  format: yaml
  label: Shiply Publish API
  slug: shiply-now-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-publish-api-openapi.yml
- filename: shiply-now-publishes-api-openapi.yml
  format: yaml
  label: Shiply Publishes API
  slug: shiply-now-publishes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-publishes-api-openapi.yml
- filename: shiply-now-sites-api-openapi.yml
  format: yaml
  label: Shiply Sites API
  slug: shiply-now-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-sites-api-openapi.yml
- filename: shiply-now-variables-api-openapi.yml
  format: yaml
  label: Shiply Variables API
  slug: shiply-now-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-variables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shiply.now
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 05:35:12 2027 GMT
  host: shiply.now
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
name: Shiply Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shiply, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shiply
provider_slug: shiply-now
slug: shiply-now-domain-security
source_filename: shiply-now-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shiply.now\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:35:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shiply.now\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shiply-now/security/shiply-now-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Hosting
- Static Sites
- Anonymous Publishing
- Serverless
---
