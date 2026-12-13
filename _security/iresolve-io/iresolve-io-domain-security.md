---
api_specs:
- filename: iresolve-io-agent-api-openapi.yml
  format: yaml
  label: iResolve Agent API
  slug: iresolve-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-agent-api-openapi.yml
- filename: iresolve-io-codemeta-json-api-openapi.yml
  format: yaml
  label: iResolve Codemeta.json API
  slug: iresolve-io-codemeta-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-codemeta-json-api-openapi.yml
- filename: iresolve-io-feed-json-api-openapi.yml
  format: yaml
  label: iResolve Feed.json API
  slug: iresolve-io-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-feed-json-api-openapi.yml
- filename: iresolve-io-feed-xml-api-openapi.yml
  format: yaml
  label: iResolve Feed.xml API
  slug: iresolve-io-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-feed-xml-api-openapi.yml
- filename: iresolve-io-integrations-api-openapi.yml
  format: yaml
  label: iResolve Integrations API
  slug: iresolve-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-integrations-api-openapi.yml
- filename: iresolve-io-well-known-api-openapi.yml
  format: yaml
  label: iResolve .well Known API
  slug: iresolve-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-well-known-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: iresolve.io
  spf: true
hosts:
- cert_expires: Jan 13 14:00:40 2027 GMT
  host: www.iresolve.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: iResolve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iResolve, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iResolve
provider_slug: iresolve-io
slug: iresolve-io-domain-security
source_filename: iresolve-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iresolve.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 14:00:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: iresolve.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iresolve-io/security/iresolve-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI conflict coaching
- private conversation rooms
- asynchronous alignment
- Dispute Resolution
---
