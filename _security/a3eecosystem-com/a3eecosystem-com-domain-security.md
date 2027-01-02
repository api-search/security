---
api_specs:
- filename: a3eecosystem-com-audio-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Audio API
  slug: a3eecosystem-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-audio-api-openapi.yml
- filename: a3eecosystem-com-auth-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Auth API
  slug: a3eecosystem-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-auth-api-openapi.yml
- filename: a3eecosystem-com-document-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Document API
  slug: a3eecosystem-com-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-document-api-openapi.yml
- filename: a3eecosystem-com-email-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Email API
  slug: a3eecosystem-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-email-api-openapi.yml
- filename: a3eecosystem-com-qr-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Qr API
  slug: a3eecosystem-com-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-qr-api-openapi.yml
- filename: a3eecosystem-com-saas-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Saas API
  slug: a3eecosystem-com-saas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-saas-api-openapi.yml
- filename: a3eecosystem-com-web-api-openapi.yml
  format: yaml
  label: A3E Ecosystem Inc. Web API
  slug: a3eecosystem-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a3eecosystem-com/openapi/a3eecosystem-com-web-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: a3eecosystem.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 10:17:55 2027 GMT
  host: a3eecosystem.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 27 10:17:55 2027 GMT
  host: api.a3eecosystem.com
  hsts: true
  hsts_max_age: 15552000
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
name: A3E Ecosystem Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A3E Ecosystem Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: A3E Ecosystem Inc.
provider_slug: a3eecosystem-com
slug: a3eecosystem-com-domain-security
source_filename: a3eecosystem-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a3eecosystem.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:17:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.a3eecosystem.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:17:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: a3eecosystem.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a3eecosystem-com/security/a3eecosystem-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Artificial Intelligence
- Small Business
- Toronto
- Company
---
