---
api_specs:
- filename: bynn-com-age-verification-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Age Verification API
  slug: bynn-com-age-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-age-verification-api-openapi.yml
- filename: bynn-com-aml-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Aml API
  slug: bynn-com-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-aml-api-openapi.yml
- filename: bynn-com-api-keys-api-openapi.yml
  format: yaml
  label: Bynn Intelligence API Keys API
  slug: bynn-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-api-keys-api-openapi.yml
- filename: bynn-com-autodoc-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Autodoc API
  slug: bynn-com-autodoc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-autodoc-api-openapi.yml
- filename: bynn-com-documents-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Documents API
  slug: bynn-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-documents-api-openapi.yml
- filename: bynn-com-dossiers-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Dossiers API
  slug: bynn-com-dossiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-dossiers-api-openapi.yml
- filename: bynn-com-face-collections-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Face Collections API
  slug: bynn-com-face-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-face-collections-api-openapi.yml
- filename: bynn-com-face-enrollment-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Face Enrollment API
  slug: bynn-com-face-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-face-enrollment-api-openapi.yml
- filename: bynn-com-face-search-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Face Search API
  slug: bynn-com-face-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-face-search-api-openapi.yml
- filename: bynn-com-moderation-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Moderation API
  slug: bynn-com-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-moderation-api-openapi.yml
- filename: bynn-com-nfc-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Nfc API
  slug: bynn-com-nfc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-nfc-api-openapi.yml
- filename: bynn-com-sessions-api-openapi.yml
  format: yaml
  label: Bynn Intelligence Sessions API
  slug: bynn-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bynn-com/openapi/bynn-com-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bynn.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: bynn.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 16:00:45 2027 GMT
  host: docs.bynn.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  6 14:59:38 2027 GMT
  host: api.bynn.com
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
name: Bynn Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bynn Intelligence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Bynn Intelligence
provider_slug: bynn-com
slug: bynn-com-domain-security
source_filename: bynn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bynn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bynn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:00:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bynn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:59:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bynn.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bynn-com/security/bynn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Enterprise
- Frontier Research
- Identity Verification
- Digital Trust
---
