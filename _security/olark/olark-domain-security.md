---
api_specs:
- filename: olark-box-api-openapi.yml
  format: yaml
  label: Olark Box API
  slug: olark-box-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olark/openapi/olark-box-api-openapi.yml
- filename: olark-chat-api-openapi.yml
  format: yaml
  label: Olark Chat API
  slug: olark-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olark/openapi/olark-chat-api-openapi.yml
- filename: olark-configure-api-openapi.yml
  format: yaml
  label: Olark Configure API
  slug: olark-configure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olark/openapi/olark-configure-api-openapi.yml
- filename: olark-rules-api-openapi.yml
  format: yaml
  label: Olark Rules API
  slug: olark-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olark/openapi/olark-rules-api-openapi.yml
- filename: olark-visitor-api-openapi.yml
  format: yaml
  label: Olark Visitor API
  slug: olark-visitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olark/openapi/olark-visitor-api-openapi.yml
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
  domain: olark.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  6 11:28:35 2027 GMT
  host: www.olark.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Olark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Olark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Olark
provider_slug: olark
slug: olark-domain-security
source_filename: olark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.olark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:28:35 2027 GMT\n  hsts: false\ndomains:\n- domain: olark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/olark/security/olark-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Live Chat
- Customer Service
- Chatbots
- Customer Engagement
- Messaging
- Accessibility
---
