---
api_specs:
- filename: beevr-ai-about-api-openapi.yml
  format: yaml
  label: BeevR About API
  slug: beevr-ai-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-about-api-openapi.yml
- filename: beevr-ai-articles-api-openapi.yml
  format: yaml
  label: BeevR Articles API
  slug: beevr-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-articles-api-openapi.yml
- filename: beevr-ai-case-studies-api-openapi.yml
  format: yaml
  label: BeevR Case Studies API
  slug: beevr-ai-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-case-studies-api-openapi.yml
- filename: beevr-ai-health-api-openapi.yml
  format: yaml
  label: BeevR Health API
  slug: beevr-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-health-api-openapi.yml
- filename: beevr-ai-pricing-api-openapi.yml
  format: yaml
  label: BeevR Pricing API
  slug: beevr-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-pricing-api-openapi.yml
- filename: beevr-ai-search-api-openapi.yml
  format: yaml
  label: BeevR Search API
  slug: beevr-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-search-api-openapi.yml
- filename: beevr-ai-services-api-openapi.yml
  format: yaml
  label: BeevR Services API
  slug: beevr-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beevr-ai/openapi/beevr-ai-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: beevr.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: beevr.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 13:37:09 2027 GMT
  host: beevr.ai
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
name: BeevR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BeevR, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BeevR
provider_slug: beevr-ai
slug: beevr-ai-domain-security
source_filename: beevr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beevr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:37:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: beevr.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: beevr.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/beevr-ai/security/beevr-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Software
- Artificial Intelligence
- Development
- Vietnam
- Regulated Industries
---
