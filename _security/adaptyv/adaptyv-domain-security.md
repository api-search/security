---
api_specs:
- filename: adaptyv-experiments-api-openapi.yml
  format: yaml
  label: Adaptyv Experiments API
  slug: adaptyv-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-experiments-api-openapi.yml
- filename: adaptyv-feedback-api-openapi.yml
  format: yaml
  label: Adaptyv Feedback API
  slug: adaptyv-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-feedback-api-openapi.yml
- filename: adaptyv-info-api-openapi.yml
  format: yaml
  label: Adaptyv Info API
  slug: adaptyv-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-info-api-openapi.yml
- filename: adaptyv-invoices-api-openapi.yml
  format: yaml
  label: Adaptyv Invoices API
  slug: adaptyv-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-invoices-api-openapi.yml
- filename: adaptyv-quotes-api-openapi.yml
  format: yaml
  label: Adaptyv Quotes API
  slug: adaptyv-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-quotes-api-openapi.yml
- filename: adaptyv-results-api-openapi.yml
  format: yaml
  label: Adaptyv Results API
  slug: adaptyv-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-results-api-openapi.yml
- filename: adaptyv-sequences-api-openapi.yml
  format: yaml
  label: Adaptyv Sequences API
  slug: adaptyv-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-sequences-api-openapi.yml
- filename: adaptyv-targets-api-openapi.yml
  format: yaml
  label: Adaptyv Targets API
  slug: adaptyv-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-targets-api-openapi.yml
- filename: adaptyv-tokens-api-openapi.yml
  format: yaml
  label: Adaptyv Tokens API
  slug: adaptyv-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-tokens-api-openapi.yml
- filename: adaptyv-updates-api-openapi.yml
  format: yaml
  label: Adaptyv Updates API
  slug: adaptyv-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-updates-api-openapi.yml
- filename: adaptyv-webhooks-api-openapi.yml
  format: yaml
  label: Adaptyv Webhooks API
  slug: adaptyv-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-webhooks-api-openapi.yml
- filename: adaptyv-whoami-api-openapi.yml
  format: yaml
  label: Adaptyv Whoami API
  slug: adaptyv-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-whoami-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: adaptyvbio.com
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
  - slack
hosts:
- cert_expires: Mar 17 01:29:22 2027 GMT
  host: www.adaptyvbio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 22:49:50 2027 GMT
  host: docs.adaptyvbio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 15:33:27 2027 GMT
  host: devs.adaptyvbio.com
  hsts: null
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
name: Adaptyv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adaptyv, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Adaptyv
provider_slug: adaptyv
slug: adaptyv-domain-security
source_filename: adaptyv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adaptyvbio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 01:29:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.adaptyvbio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:49:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: devs.adaptyvbio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:33:27 2027 GMT\n  hsts: null\ndomains:\n- domain: adaptyvbio.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adaptyv/security/adaptyv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Biotechnology
- Artificial Intelligence
- Protein Design
- Automation
---
