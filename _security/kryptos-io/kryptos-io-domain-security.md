---
api_specs:
- filename: kryptos-io-api-openapi-generated.yml
  format: yaml
  label: kryptos-io api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptos-io/openapi/_ae-authored/kryptos-io-api-openapi-generated.yml
- filename: kryptos-io-authentication-openapi-generated.yml
  format: yaml
  label: kryptos-io authentication API
  slug: authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptos-io/openapi/_ae-authored/kryptos-io-authentication-openapi-generated.yml
- filename: kryptos-io-core-openapi-generated.yml
  format: yaml
  label: kryptos-io core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptos-io/openapi/_ae-authored/kryptos-io-core-openapi-generated.yml
- filename: kryptos-io-kryptos-connect-openapi-generated.yml
  format: yaml
  label: kryptos-io kryptos connect API
  slug: kryptos-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptos-io/openapi/_ae-authored/kryptos-io-kryptos-connect-openapi-generated.yml
- filename: kryptos-io-reference-openapi-generated.yml
  format: yaml
  label: kryptos-io reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptos-io/openapi/_ae-authored/kryptos-io-reference-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kryptos.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Jan 17 12:47:38 2027 GMT
  host: kryptos.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 21:46:28 2027 GMT
  host: docs.kryptos.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 21:46:28 2027 GMT
  host: api-v2.kryptos.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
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
name: kryptos-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kryptos-io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: kryptos-io
provider_slug: kryptos-io
slug: kryptos-io-domain-security
source_filename: kryptos-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kryptos.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:47:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kryptos.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:46:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api-v2.kryptos.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:46:28 2027 GMT\n  hsts: null\ndomains:\n- domain: kryptos.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kryptos-io/security/kryptos-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Finance
- Portfolio
- Tax
---
