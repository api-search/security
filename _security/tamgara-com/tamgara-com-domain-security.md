---
api_specs:
- filename: tamgara-com-account-api-openapi.yml
  format: yaml
  label: Tamgara Account API
  slug: tamgara-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-account-api-openapi.yml
- filename: tamgara-com-categories-api-openapi.yml
  format: yaml
  label: Tamgara Categories API
  slug: tamgara-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-categories-api-openapi.yml
- filename: tamgara-com-info-api-openapi.yml
  format: yaml
  label: Tamgara Info API
  slug: tamgara-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-info-api-openapi.yml
- filename: tamgara-com-languages-api-openapi.yml
  format: yaml
  label: Tamgara Languages API
  slug: tamgara-com-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-languages-api-openapi.yml
- filename: tamgara-com-locales-api-openapi.yml
  format: yaml
  label: Tamgara Locales API
  slug: tamgara-com-locales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-locales-api-openapi.yml
- filename: tamgara-com-providers-api-openapi.yml
  format: yaml
  label: Tamgara Providers API
  slug: tamgara-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-providers-api-openapi.yml
- filename: tamgara-com-templates-api-openapi.yml
  format: yaml
  label: Tamgara Templates API
  slug: tamgara-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-templates-api-openapi.yml
- filename: tamgara-com-tools-api-openapi.yml
  format: yaml
  label: Tamgara Tools API
  slug: tamgara-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-tools-api-openapi.yml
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
  domain: tamgara.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 16:02:05 2027 GMT
  host: tamgara.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:02:05 2027 GMT
  host: api.tamgara.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tamgara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tamgara, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tamgara
provider_slug: tamgara-com
slug: tamgara-com-domain-security
source_filename: tamgara-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tamgara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 16:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tamgara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:02:05 2027 GMT\n  hsts: null\ndomains:\n- domain: tamgara.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tamgara-com/security/tamgara-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- E-Signature
- Multilingual
- Privacy
---
