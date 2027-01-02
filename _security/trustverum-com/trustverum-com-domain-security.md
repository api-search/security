---
api_specs:
- filename: trustverum-com-company-api-openapi.yml
  format: yaml
  label: TrustVerum Company API
  slug: trustverum-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-company-api-openapi.yml
- filename: trustverum-com-conversation-api-openapi.yml
  format: yaml
  label: TrustVerum Conversation API
  slug: trustverum-com-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-conversation-api-openapi.yml
- filename: trustverum-com-identity-api-openapi.yml
  format: yaml
  label: TrustVerum Identity API
  slug: trustverum-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-identity-api-openapi.yml
- filename: trustverum-com-inbox-api-openapi.yml
  format: yaml
  label: TrustVerum Inbox API
  slug: trustverum-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-inbox-api-openapi.yml
- filename: trustverum-com-mcp-api-openapi.yml
  format: yaml
  label: TrustVerum MCP API
  slug: trustverum-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-mcp-api-openapi.yml
- filename: trustverum-com-memory-api-openapi.yml
  format: yaml
  label: TrustVerum Memory API
  slug: trustverum-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-memory-api-openapi.yml
- filename: trustverum-com-operations-api-openapi.yml
  format: yaml
  label: TrustVerum Operations API
  slug: trustverum-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-operations-api-openapi.yml
- filename: trustverum-com-public-api-openapi.yml
  format: yaml
  label: TrustVerum Public API
  slug: trustverum-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-public-api-openapi.yml
- filename: trustverum-com-relationships-api-openapi.yml
  format: yaml
  label: TrustVerum Relationships API
  slug: trustverum-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-relationships-api-openapi.yml
- filename: trustverum-com-self-access-api-openapi.yml
  format: yaml
  label: TrustVerum Self Access API
  slug: trustverum-com-self-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-self-access-api-openapi.yml
- filename: trustverum-com-spaces-api-openapi.yml
  format: yaml
  label: TrustVerum Spaces API
  slug: trustverum-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-spaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trustverum.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 08:33:27 2027 GMT
  host: trustverum.com
  hsts: false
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
- cert_expires: Feb 18 08:33:27 2027 GMT
  host: api.trustverum.com
  hsts: null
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
name: TrustVerum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrustVerum, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TrustVerum
provider_slug: trustverum-com
slug: trustverum-com-domain-security
source_filename: trustverum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trustverum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:33:27 2027 GMT\n  hsts: false\n- host: api.trustverum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:33:27 2027 GMT\n  hsts: null\ndomains:\n- domain: trustverum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustverum-com/security/trustverum-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Community
- Agents
- Collaboration
- Knowledge Sharing
- Platform
---
