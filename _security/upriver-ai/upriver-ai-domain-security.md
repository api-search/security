---
api_specs:
- filename: upriver-ai-account-api-openapi.yml
  format: yaml
  label: upriver-ai Account API
  slug: upriver-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-account-api-openapi.yml
- filename: upriver-ai-audience-api-openapi.yml
  format: yaml
  label: upriver-ai Audience API
  slug: upriver-ai-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-audience-api-openapi.yml
- filename: upriver-ai-brands-api-openapi.yml
  format: yaml
  label: upriver-ai Brands API
  slug: upriver-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-brands-api-openapi.yml
- filename: upriver-ai-breakout-feeds-api-openapi.yml
  format: yaml
  label: upriver-ai Breakout Feeds API
  slug: upriver-ai-breakout-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-breakout-feeds-api-openapi.yml
- filename: upriver-ai-breakout-topics-api-openapi.yml
  format: yaml
  label: upriver-ai Breakout Topics API
  slug: upriver-ai-breakout-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-breakout-topics-api-openapi.yml
- filename: upriver-ai-creators-api-openapi.yml
  format: yaml
  label: upriver-ai Creators API
  slug: upriver-ai-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-creators-api-openapi.yml
- filename: upriver-ai-images-api-openapi.yml
  format: yaml
  label: upriver-ai Images API
  slug: upriver-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-images-api-openapi.yml
- filename: upriver-ai-products-api-openapi.yml
  format: yaml
  label: upriver-ai Products API
  slug: upriver-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-products-api-openapi.yml
- filename: upriver-ai-sponsorships-api-openapi.yml
  format: yaml
  label: upriver-ai Sponsorships API
  slug: upriver-ai-sponsorships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-sponsorships-api-openapi.yml
- filename: upriver-ai-taxonomy-api-openapi.yml
  format: yaml
  label: upriver-ai Taxonomy API
  slug: upriver-ai-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-taxonomy-api-openapi.yml
- filename: upriver-ai-trends-api-openapi.yml
  format: yaml
  label: upriver-ai Trends API
  slug: upriver-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-trends-api-openapi.yml
- filename: upriver-ai-trends-radar-beta-api-openapi.yml
  format: yaml
  label: upriver-ai Trends Radar (Beta) API
  slug: upriver-ai-trends-radar-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upriver-ai/openapi/upriver-ai-trends-radar-beta-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "ssl.com"
  - 0 issue "pki.goog"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upriver.ai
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
- cert_expires: Jan 17 23:42:44 2027 GMT
  host: upriver.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 18:02:18 2027 GMT
  host: docs.upriver.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 04:59:36 2027 GMT
  host: api.upriver.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: upriver-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for upriver-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: upriver-ai
provider_slug: upriver-ai
slug: upriver-ai-domain-security
source_filename: upriver-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upriver.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:42:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.upriver.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:02:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.upriver.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 04:59:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: upriver.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upriver-ai/security/upriver-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketing
- Data
- Creators
- Brands
- Trends
- Sponsorship
---
