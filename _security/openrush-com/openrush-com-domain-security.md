---
api_specs:
- filename: openrush-com-admin-api-openapi.yml
  format: yaml
  label: OpenRush Admin API
  slug: openrush-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-admin-api-openapi.yml
- filename: openrush-com-billing-api-openapi.yml
  format: yaml
  label: OpenRush Billing API
  slug: openrush-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-billing-api-openapi.yml
- filename: openrush-com-connections-api-openapi.yml
  format: yaml
  label: OpenRush Connections API
  slug: openrush-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-connections-api-openapi.yml
- filename: openrush-com-me-api-openapi.yml
  format: yaml
  label: OpenRush Me API
  slug: openrush-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-me-api-openapi.yml
- filename: openrush-com-meta-api-openapi.yml
  format: yaml
  label: OpenRush Meta API
  slug: openrush-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-meta-api-openapi.yml
- filename: openrush-com-monitoring-api-openapi.yml
  format: yaml
  label: OpenRush Monitoring API
  slug: openrush-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-monitoring-api-openapi.yml
- filename: openrush-com-team-api-openapi.yml
  format: yaml
  label: OpenRush Team API
  slug: openrush-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-team-api-openapi.yml
- filename: openrush-com-tools-api-openapi.yml
  format: yaml
  label: OpenRush Tools API
  slug: openrush-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-tools-api-openapi.yml
- filename: openrush-com-webhooks-api-openapi.yml
  format: yaml
  label: OpenRush Webhooks API
  slug: openrush-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-webhooks-api-openapi.yml
- filename: openrush-com-websites-api-openapi.yml
  format: yaml
  label: OpenRush Websites API
  slug: openrush-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrush-com/openapi/openrush-com-websites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openrush.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 03:25:58 2027 GMT
  host: openrush.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 12:39:15 2027 GMT
  host: www.openrush.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 12:48:06 2027 GMT
  host: api.openrush.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenRush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenRush, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenRush
provider_slug: openrush-com
slug: openrush-com-domain-security
source_filename: openrush-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openrush.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:25:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.openrush.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:39:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.openrush.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:48:06 2027 GMT\n  hsts: null\ndomains:\n- domain: openrush.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openrush-com/security/openrush-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing Intelligence
- SEO
- AI Agents
- Data API
- Competitor Analysis
---
