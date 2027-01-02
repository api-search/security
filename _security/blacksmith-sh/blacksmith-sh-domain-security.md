---
api_specs:
- filename: blacksmith-sh-openapi.yml
  format: yaml
  label: Blacksmith GitHub Actions Runners
  slug: github-actions-runners
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksmith-sh/openapi/_original/blacksmith-sh-openapi.yml
- filename: blacksmith-sh-openapi.yml
  format: yaml
  label: Blacksmith Docker Builds
  slug: docker-builds
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksmith-sh/openapi/_original/blacksmith-sh-openapi.yml
- filename: blacksmith-sh-openapi.yml
  format: yaml
  label: Blacksmith Cache
  slug: cache
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksmith-sh/openapi/_original/blacksmith-sh-openapi.yml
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
  domain: blacksmith.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Mar 11 20:21:30 2027 GMT
  host: www.blacksmith.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 14:42:48 2027 GMT
  host: docs.blacksmith.sh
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
- cert_expires: Mar  1 14:42:48 2027 GMT
  host: app.blacksmith.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blacksmith Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blacksmith, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blacksmith
provider_slug: blacksmith-sh
slug: blacksmith-sh-domain-security
source_filename: blacksmith-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blacksmith.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:21:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.blacksmith.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:42:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.blacksmith.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:42:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blacksmith.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blacksmith-sh/security/blacksmith-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CI/CD
- GitHub Actions
- Runners
- Caching
- Docker
- Developer Tools
---
