---
api_specs:
- filename: gengo-account-api-openapi.yml
  format: yaml
  label: Gengo Account API
  slug: gengo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-account-api-openapi.yml
- filename: gengo-glossary-api-openapi.yml
  format: yaml
  label: Gengo Glossary API
  slug: gengo-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-glossary-api-openapi.yml
- filename: gengo-job-api-openapi.yml
  format: yaml
  label: Gengo Job API
  slug: gengo-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-job-api-openapi.yml
- filename: gengo-jobs-api-openapi.yml
  format: yaml
  label: Gengo Jobs API
  slug: gengo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-jobs-api-openapi.yml
- filename: gengo-order-api-openapi.yml
  format: yaml
  label: Gengo Order API
  slug: gengo-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-order-api-openapi.yml
- filename: gengo-service-api-openapi.yml
  format: yaml
  label: Gengo Service API
  slug: gengo-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-service-api-openapi.yml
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
  domain: gengo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: gengo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 22:51:19 2027 GMT
  host: developers.gengo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: api.gengo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gengo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gengo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gengo
provider_slug: gengo
slug: gengo-domain-security
source_filename: gengo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gengo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\n- host: developers.gengo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 22:51:19 2027 GMT\n  hsts: false\n- host: api.gengo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: gengo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gengo/security/gengo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Translation
- Localization
- Human Translation
- Language Services
- Internationalization
- Content
- Text
---
