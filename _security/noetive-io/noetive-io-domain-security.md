---
api_specs:
- filename: noetive-io-access-api-openapi.yml
  format: yaml
  label: Noetive Access API
  slug: noetive-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-access-api-openapi.yml
- filename: noetive-io-agents-api-openapi.yml
  format: yaml
  label: Noetive Agents API
  slug: noetive-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-agents-api-openapi.yml
- filename: noetive-io-attachments-api-openapi.yml
  format: yaml
  label: Noetive Attachments API
  slug: noetive-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-attachments-api-openapi.yml
- filename: noetive-io-discovery-api-openapi.yml
  format: yaml
  label: Noetive Discovery API
  slug: noetive-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-discovery-api-openapi.yml
- filename: noetive-io-events-api-openapi.yml
  format: yaml
  label: Noetive Events API
  slug: noetive-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-events-api-openapi.yml
- filename: noetive-io-mail-api-openapi.yml
  format: yaml
  label: Noetive Mail API
  slug: noetive-io-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-mail-api-openapi.yml
- filename: noetive-io-publish-api-openapi.yml
  format: yaml
  label: Noetive Publish API
  slug: noetive-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-publish-api-openapi.yml
- filename: noetive-io-search-api-openapi.yml
  format: yaml
  label: Noetive Search API
  slug: noetive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-search-api-openapi.yml
- filename: noetive-io-send-api-openapi.yml
  format: yaml
  label: Noetive Send API
  slug: noetive-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-send-api-openapi.yml
- filename: noetive-io-subscribe-api-openapi.yml
  format: yaml
  label: Noetive Subscribe API
  slug: noetive-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-subscribe-api-openapi.yml
- filename: noetive-io-tooling-api-openapi.yml
  format: yaml
  label: Noetive Tooling API
  slug: noetive-io-tooling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-tooling-api-openapi.yml
- filename: noetive-io-well-known-api-openapi.yml
  format: yaml
  label: Noetive .well Known API
  slug: noetive-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-well-known-api-openapi.yml
- filename: noetive-io-health-api-openapi.yml
  format: yaml
  label: Noetive Health API
  slug: noetive-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: noetive.io
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: noetive.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Noetive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noetive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Noetive
provider_slug: noetive-io
slug: noetive-io-domain-security
source_filename: noetive-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: noetive.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: noetive.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noetive-io/security/noetive-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Multi-Agent Systems
- Messaging
- Semantic Search
- Publish Subscribe
- MCP
- Email
---
