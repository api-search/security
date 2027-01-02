---
api_specs:
- filename: upspring-ai-ads-api-openapi.yml
  format: yaml
  label: upspring-ai Ads API
  slug: upspring-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upspring-ai/openapi/upspring-ai-ads-api-openapi.yml
- filename: upspring-ai-advertisers-api-openapi.yml
  format: yaml
  label: upspring-ai Advertisers API
  slug: upspring-ai-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upspring-ai/openapi/upspring-ai-advertisers-api-openapi.yml
- filename: upspring-ai-docs-api-openapi.yml
  format: yaml
  label: upspring-ai Docs API
  slug: upspring-ai-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upspring-ai/openapi/upspring-ai-docs-api-openapi.yml
- filename: upspring-ai-taxonomy-api-openapi.yml
  format: yaml
  label: upspring-ai Taxonomy API
  slug: upspring-ai-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upspring-ai/openapi/upspring-ai-taxonomy-api-openapi.yml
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
  domain: upspring.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 09:01:52 2027 GMT
  host: www.upspring.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 14:59:45 2027 GMT
  host: public-api.upspring.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: upspring-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for upspring-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: upspring-ai
provider_slug: upspring-ai
slug: upspring-ai-domain-security
source_filename: upspring-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upspring.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 09:01:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public-api.upspring.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 14:59:45 2027 GMT\n  hsts: false\ndomains:\n- domain: upspring.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upspring-ai/security/upspring-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Artificial Intelligence
- Data
- Marketing
- Platform
---
