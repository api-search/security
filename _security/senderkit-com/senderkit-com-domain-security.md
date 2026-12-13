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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: senderkit.com
  spf: true
hosts:
- cert_expires: Dec 30 04:05:36 2026 GMT
  host: senderkit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SenderKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SenderKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SenderKit
provider_slug: senderkit-com
slug: senderkit-com-domain-security
source_filename: senderkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: senderkit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 04:05:36 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: senderkit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/senderkit-com/security/senderkit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Email
- SMS
- Push
---
