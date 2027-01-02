---
api_specs:
- filename: opentrends-io-ai-events-api-openapi.yml
  format: yaml
  label: OpenTrends Ai Events API
  slug: opentrends-io-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-ai-events-api-openapi.yml
- filename: opentrends-io-companies-api-openapi.yml
  format: yaml
  label: OpenTrends Companies API
  slug: opentrends-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-companies-api-openapi.yml
- filename: opentrends-io-skills-api-openapi.yml
  format: yaml
  label: OpenTrends Skills API
  slug: opentrends-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-skills-api-openapi.yml
- filename: opentrends-io-sources-api-openapi.yml
  format: yaml
  label: OpenTrends Sources API
  slug: opentrends-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-sources-api-openapi.yml
- filename: opentrends-io-stories-api-openapi.yml
  format: yaml
  label: OpenTrends Stories API
  slug: opentrends-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-stories-api-openapi.yml
- filename: opentrends-io-topics-api-openapi.yml
  format: yaml
  label: OpenTrends Topics API
  slug: opentrends-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-topics-api-openapi.yml
- filename: opentrends-io-trends-api-openapi.yml
  format: yaml
  label: OpenTrends Trends API
  slug: opentrends-io-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentrends-io/openapi/opentrends-io-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opentrends.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 14:31:16 2027 GMT
  host: opentrends.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenTrends Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTrends, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenTrends
provider_slug: opentrends-io
slug: opentrends-io-domain-security
source_filename: opentrends-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentrends.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:31:16 2027 GMT\n  hsts: false\ndomains:\n- domain: opentrends.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentrends-io/security/opentrends-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- News
- Artificial Intelligence
- Technology News
- News Aggregation
- MCP
- RSS
- Open Source
- Agent Skills
---
