---
api_specs:
- filename: esendex-credential-management-api-openapi.yml
  format: yaml
  label: Esendex Credential Management API
  slug: esendex-credential-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esendex/openapi/esendex-credential-management-api-openapi.yml
- filename: esendex-message-dispatcher-api-openapi.yml
  format: yaml
  label: Esendex Message Dispatcher API
  slug: esendex-message-dispatcher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esendex/openapi/esendex-message-dispatcher-api-openapi.yml
- filename: esendex-message-headers-api-openapi.yml
  format: yaml
  label: Esendex Message Headers API
  slug: esendex-message-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esendex/openapi/esendex-message-headers-api-openapi.yml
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
  domain: esendex.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: www.esendex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 18:19:54 2027 GMT
  host: developers.esendex.com
  hsts: false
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
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: api.esendex.com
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
name: Esendex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Esendex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Esendex
provider_slug: esendex
slug: esendex-domain-security
source_filename: esendex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.esendex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.esendex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:19:54 2027 GMT\n  hsts: false\n- host: api.esendex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: esendex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n\
  \  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esendex/security/esendex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SMS
- Messaging
- Communications
- Business
---
