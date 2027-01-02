---
api_specs:
- filename: prospy-io-alerts-api-openapi.yml
  format: yaml
  label: Prospy Alerts API
  slug: prospy-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-alerts-api-openapi.yml
- filename: prospy-io-categories-api-openapi.yml
  format: yaml
  label: Prospy Categories API
  slug: prospy-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-categories-api-openapi.yml
- filename: prospy-io-keyword-groups-api-openapi.yml
  format: yaml
  label: Prospy Keyword Groups API
  slug: prospy-io-keyword-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-keyword-groups-api-openapi.yml
- filename: prospy-io-keywords-api-openapi.yml
  format: yaml
  label: Prospy Keywords API
  slug: prospy-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-keywords-api-openapi.yml
- filename: prospy-io-me-api-openapi.yml
  format: yaml
  label: Prospy Me API
  slug: prospy-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-me-api-openapi.yml
- filename: prospy-io-mentions-api-openapi.yml
  format: yaml
  label: Prospy Mentions API
  slug: prospy-io-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-mentions-api-openapi.yml
- filename: prospy-io-projects-api-openapi.yml
  format: yaml
  label: Prospy Projects API
  slug: prospy-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-projects-api-openapi.yml
- filename: prospy-io-saved-views-api-openapi.yml
  format: yaml
  label: Prospy Saved Views API
  slug: prospy-io-saved-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-saved-views-api-openapi.yml
- filename: prospy-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Prospy Webhook Deliveries API
  slug: prospy-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-webhook-deliveries-api-openapi.yml
- filename: prospy-io-webhooks-api-openapi.yml
  format: yaml
  label: Prospy Webhooks API
  slug: prospy-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prospy.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 10:25:28 2027 GMT
  host: prospy.io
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
name: Prospy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prospy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prospy
provider_slug: prospy-io
slug: prospy-io-domain-security
source_filename: prospy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prospy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:25:28 2027 GMT\n  hsts: false\ndomains:\n- domain: prospy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prospy-io/security/prospy-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Listening
- Lead Generation
- Brand Monitoring
- AI Search Visibility
- Reddit
- MCP
- Webhook
- Marketing
---
