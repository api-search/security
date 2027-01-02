---
api_specs:
- filename: relaymcp-net-domains-api-openapi.yml
  format: yaml
  label: RelayMCP Domains API
  slug: relaymcp-net-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-domains-api-openapi.yml
- filename: relaymcp-net-events-api-openapi.yml
  format: yaml
  label: RelayMCP Events API
  slug: relaymcp-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-events-api-openapi.yml
- filename: relaymcp-net-inboxes-api-openapi.yml
  format: yaml
  label: RelayMCP Inboxes API
  slug: relaymcp-net-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-inboxes-api-openapi.yml
- filename: relaymcp-net-links-api-openapi.yml
  format: yaml
  label: RelayMCP Links API
  slug: relaymcp-net-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-links-api-openapi.yml
- filename: relaymcp-net-messages-api-openapi.yml
  format: yaml
  label: RelayMCP Messages API
  slug: relaymcp-net-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-messages-api-openapi.yml
- filename: relaymcp-net-webhooks-api-openapi.yml
  format: yaml
  label: RelayMCP Webhooks API
  slug: relaymcp-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: relaymcp.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 17:10:25 2027 GMT
  host: www.relaymcp.net
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RelayMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RelayMCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RelayMCP
provider_slug: relaymcp-net
slug: relaymcp-net-domain-security
source_filename: relaymcp-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.relaymcp.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:10:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: relaymcp.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relaymcp-net/security/relaymcp-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- Inbox
---
