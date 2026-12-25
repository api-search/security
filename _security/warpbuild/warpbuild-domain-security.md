---
api_specs:
- filename: warpbuild-v1-runner-images-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Runner Images API
  slug: warpbuild-v1-runner-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-runner-images-api-openapi.yml
- filename: warpbuild-v1-runners-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Runners API
  slug: warpbuild-v1-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-runners-api-openapi.yml
- filename: warpbuild-v1-stacks-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Stacks API
  slug: warpbuild-v1-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-stacks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: warpbuild.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 12:09:49 2027 GMT
  host: www.warpbuild.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WarpBuild Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WarpBuild, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WarpBuild
provider_slug: warpbuild
slug: warpbuild-domain-security
source_filename: warpbuild-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.warpbuild.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:09:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: warpbuild.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warpbuild/security/warpbuild-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CI/CD
- GitHub Actions
- Build Runners
- Developer Tools
- DevOps
- Docker
- Cloud Infrastructure
- Caching
---
