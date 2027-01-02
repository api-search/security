---
api_specs:
- filename: whisper-online-a2a-api-openapi.yml
  format: yaml
  label: Whisper Security A2a API
  slug: whisper-online-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-a2a-api-openapi.yml
- filename: whisper-online-checkpoint-api-openapi.yml
  format: yaml
  label: Whisper Security Checkpoint API
  slug: whisper-online-checkpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-checkpoint-api-openapi.yml
- filename: whisper-online-consistency-api-openapi.yml
  format: yaml
  label: Whisper Security Consistency API
  slug: whisper-online-consistency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-consistency-api-openapi.yml
- filename: whisper-online-inclusion-api-openapi.yml
  format: yaml
  label: Whisper Security Inclusion API
  slug: whisper-online-inclusion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-inclusion-api-openapi.yml
- filename: whisper-online-menu-api-openapi.yml
  format: yaml
  label: Whisper Security Menu API
  slug: whisper-online-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-menu-api-openapi.yml
- filename: whisper-online-query-api-openapi.yml
  format: yaml
  label: Whisper Security Query API
  slug: whisper-online-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-query-api-openapi.yml
- filename: whisper-online-tile-api-openapi.yml
  format: yaml
  label: Whisper Security Tile API
  slug: whisper-online-tile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-tile-api-openapi.yml
- filename: whisper-online-verify-identity-api-openapi.yml
  format: yaml
  label: Whisper Security Verify Identity API
  slug: whisper-online-verify-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-verify-identity-api-openapi.yml
- filename: whisper-online-well-known-api-openapi.yml
  format: yaml
  label: Whisper Security .well Known API
  slug: whisper-online-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@whisper.security"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: whisper.online
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: whisper.security
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - slack
hosts:
- cert_expires: Feb 16 19:17:23 2027 GMT
  host: whisper.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 19:06:10 2027 GMT
  host: graph.whisper.online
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
- cert_expires: Feb  1 02:54:04 2027 GMT
  host: www.whisper.security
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Whisper Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whisper Security, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Whisper Security
provider_slug: whisper-online
slug: whisper-online-domain-security
source_filename: whisper-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whisper.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:17:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: graph.whisper.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:06:10 2027 GMT\n  hsts: null\n- host: www.whisper.security\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 02:54:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whisper.online\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild\
  \ \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@whisper.security\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: whisper.security\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whisper-online/security/whisper-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agent Identity
- Agents
- IPv6
- DNS
- DNSSEC
- Threat Intelligence
- Security
- Egress
- A2A
- MCP
- RDAP
- Transparency Log
- Graph Database
- Agent-Native
- Netherlands
---
