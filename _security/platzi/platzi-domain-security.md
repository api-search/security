---
api_specs:
- filename: platzi-auth-api-openapi.yml
  format: yaml
  label: Platzi Auth API
  slug: platzi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platzi/openapi/platzi-auth-api-openapi.yml
- filename: platzi-categories-api-openapi.yml
  format: yaml
  label: Platzi Categories API
  slug: platzi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platzi/openapi/platzi-categories-api-openapi.yml
- filename: platzi-files-api-openapi.yml
  format: yaml
  label: Platzi Files API
  slug: platzi-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platzi/openapi/platzi-files-api-openapi.yml
- filename: platzi-locations-api-openapi.yml
  format: yaml
  label: Platzi Locations API
  slug: platzi-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platzi/openapi/platzi-locations-api-openapi.yml
- filename: platzi-products-api-openapi.yml
  format: yaml
  label: Platzi Products API
  slug: platzi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platzi/openapi/platzi-products-api-openapi.yml
- filename: platzi-users-api-openapi.yml
  format: yaml
  label: Platzi Users API
  slug: platzi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platzi/openapi/platzi-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: platzi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - facebook
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: escuelajs.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 01:36:40 2027 GMT
  host: www.platzi.com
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
- host: fakeapi.platzi.com
  https: false
  https_record:
    present: false
- host: api.escuelajs.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Platzi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Platzi, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Platzi
provider_slug: platzi
slug: platzi-domain-security
source_filename: platzi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.platzi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:36:40 2027 GMT\n  hsts: null\n- host: fakeapi.platzi.com\n  https_record:\n    present: false\n  https: false\n- host: api.escuelajs.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: platzi.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: escuelajs.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/platzi/security/platzi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Education
- E-Commerce
- Product
- Mock API
- Prototyping
- REST
- GraphQL
- Fake Store
- Developer Tools
---
