---
api_specs:
- filename: ipand-io-ai-traffic-google-api-openapi.yml
  format: yaml
  label: iPand AI traffic (Google) API
  slug: ipand-io-ai-traffic-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-ai-traffic-google-api-openapi.yml
- filename: ipand-io-brands-api-openapi.yml
  format: yaml
  label: iPand Brands API
  slug: ipand-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-brands-api-openapi.yml
- filename: ipand-io-market-api-openapi.yml
  format: yaml
  label: iPand Market API
  slug: ipand-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-market-api-openapi.yml
- filename: ipand-io-perception-api-openapi.yml
  format: yaml
  label: iPand Perception API
  slug: ipand-io-perception-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-perception-api-openapi.yml
- filename: ipand-io-prompts-api-openapi.yml
  format: yaml
  label: iPand Prompts API
  slug: ipand-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-prompts-api-openapi.yml
- filename: ipand-io-recommendations-and-tasks-api-openapi.yml
  format: yaml
  label: iPand Recommendations and tasks API
  slug: ipand-io-recommendations-and-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-recommendations-and-tasks-api-openapi.yml
- filename: ipand-io-sources-api-openapi.yml
  format: yaml
  label: iPand Sources API
  slug: ipand-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-sources-api-openapi.yml
- filename: ipand-io-technical-api-openapi.yml
  format: yaml
  label: iPand Technical API
  slug: ipand-io-technical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-technical-api-openapi.yml
- filename: ipand-io-visibility-api-openapi.yml
  format: yaml
  label: iPand Visibility API
  slug: ipand-io-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-visibility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ipand.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: ipand.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: iPand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iPand, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: iPand
provider_slug: ipand-io
slug: ipand-io-domain-security
source_filename: ipand-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ipand.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ipand.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipand-io/security/ipand-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- SEO
- Brand Monitoring
- Analytics
- MCP
---
