---
api_specs:
- filename: augments-dev-2026-07-28-openapi-generated.yml
  format: yaml
  label: augments-dev 2026 07 28 API
  slug: 2026-07-28-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augments-dev/openapi/_ae-authored/augments-dev-2026-07-28-openapi-generated.yml
- filename: augments-dev-core-openapi-generated.yml
  format: yaml
  label: augments-dev core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augments-dev/openapi/_ae-authored/augments-dev-core-openapi-generated.yml
- filename: augments-dev-draft-openapi-generated.yml
  format: yaml
  label: augments-dev draft API
  slug: draft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augments-dev/openapi/_ae-authored/augments-dev-draft-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: augments.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modelcontextprotocol.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 05:13:05 2027 GMT
  host: augments.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 00:46:33 2027 GMT
  host: modelcontextprotocol.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 08:25:21 2027 GMT
  host: registry.modelcontextprotocol.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: augments-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for augments-dev, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: augments-dev
provider_slug: augments-dev
slug: augments-dev-domain-security
source_filename: augments-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: augments.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 05:13:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: modelcontextprotocol.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:46:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: registry.modelcontextprotocol.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:25:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: augments.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: modelcontextprotocol.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/augments-dev/security/augments-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- TypeScript
- npm
- Documentation
- Code Examples
---
