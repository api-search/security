---
api_specs:
- filename: mocko-core-openapi-generated.yml
  format: yaml
  label: Mocko core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocko/openapi/_ae-authored/mocko-core-openapi-generated.yml
- filename: mocko-creating-mocks-openapi-generated.yml
  format: yaml
  label: Mocko creating mocks API
  slug: creating-mocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocko/openapi/_ae-authored/mocko-creating-mocks-openapi-generated.yml
- filename: mocko-recipes-openapi-generated.yml
  format: yaml
  label: Mocko Recipes Overview API
  slug: recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocko/openapi/_ae-authored/mocko-recipes-openapi-generated.yml
- filename: mocko-v1-openapi-generated.yml
  format: yaml
  label: Mocko Legacy v1 docs API
  slug: v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocko/openapi/_ae-authored/mocko-v1-openapi-generated.yml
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
  domain: mocko.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mockoapp.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 17:26:49 2027 GMT
  host: mocko.dev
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
- cert_expires: Mar  8 20:59:45 2027 GMT
  host: demo-api.mockoapp.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mocko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mocko, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mocko
provider_slug: mocko
slug: mocko-domain-security
source_filename: mocko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mocko.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:26:49 2027 GMT\n  hsts: null\n- host: demo-api.mockoapp.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:59:45 2027 GMT\n  hsts: null\ndomains:\n- domain: mocko.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mockoapp.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mocko/security/mocko-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- API Mocking
- Development Tools
- Testing
- Collaboration
---
