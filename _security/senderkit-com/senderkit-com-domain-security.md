---
api_specs:
- filename: senderkit-com-context-api-openapi.yml
  format: yaml
  label: SenderKit Context API
  slug: senderkit-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-context-api-openapi.yml
- filename: senderkit-com-inbound-api-openapi.yml
  format: yaml
  label: SenderKit Inbound API
  slug: senderkit-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-inbound-api-openapi.yml
- filename: senderkit-com-messages-api-openapi.yml
  format: yaml
  label: SenderKit Messages API
  slug: senderkit-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-messages-api-openapi.yml
- filename: senderkit-com-send-api-openapi.yml
  format: yaml
  label: SenderKit Send API
  slug: senderkit-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-send-api-openapi.yml
- filename: senderkit-com-templates-api-openapi.yml
  format: yaml
  label: SenderKit Templates API
  slug: senderkit-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-templates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: senderkit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 06:28:18 2027 GMT
  host: www.senderkit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 22:11:04 2027 GMT
  host: docs.senderkit.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  5 05:46:41 2027 GMT
  host: api.senderkit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SenderKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SenderKit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SenderKit
provider_slug: senderkit-com
slug: senderkit-com-domain-security
source_filename: senderkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.senderkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:28:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.senderkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:11:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.senderkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 05:46:41 2027 GMT\n  hsts: null\ndomains:\n- domain: senderkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/senderkit-com/security/senderkit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Email
- SMS
- Push
---
