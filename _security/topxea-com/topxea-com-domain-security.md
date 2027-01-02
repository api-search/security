---
api_specs:
- filename: topxea-com-anthropic-compatible-api-openapi.yml
  format: yaml
  label: topxea-com Anthropic Compatible API
  slug: topxea-com-anthropic-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topxea-com/openapi/topxea-com-anthropic-compatible-api-openapi.yml
- filename: topxea-com-openai-compatible-api-openapi.yml
  format: yaml
  label: topxea-com Open AI Compatible API
  slug: topxea-com-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topxea-com/openapi/topxea-com-openai-compatible-api-openapi.yml
- filename: topxea-com-public-api-openapi.yml
  format: yaml
  label: topxea-com Public API
  slug: topxea-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topxea-com/openapi/topxea-com-public-api-openapi.yml
- filename: topxea-com-typesafe-api-openapi.yml
  format: yaml
  label: topxea-com Type Safe API
  slug: topxea-com-typesafe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topxea-com/openapi/topxea-com-typesafe-api-openapi.yml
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
  domain: topxea.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 07:54:46 2027 GMT
  host: topxea.com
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
- cert_expires: Feb  3 07:54:46 2027 GMT
  host: ai.topxea.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: topxea-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for topxea-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: topxea-com
provider_slug: topxea-com
slug: topxea-com-domain-security
source_filename: topxea-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: topxea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:54:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ai.topxea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:54:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: topxea.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/topxea-com/security/topxea-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Data
- Finance
- Research
---
