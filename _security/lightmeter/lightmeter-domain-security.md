---
api_specs:
- filename: lightmeter-attention-api-openapi.yml
  format: yaml
  label: Lightmeter Attention API
  slug: lightmeter-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-attention-api-openapi.yml
- filename: lightmeter-billing-api-openapi.yml
  format: yaml
  label: Lightmeter Billing API
  slug: lightmeter-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-billing-api-openapi.yml
- filename: lightmeter-blocklists-api-openapi.yml
  format: yaml
  label: Lightmeter Blocklists API
  slug: lightmeter-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-blocklists-api-openapi.yml
- filename: lightmeter-campaign-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Campaign Analytics API
  slug: lightmeter-campaign-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaign-analytics-api-openapi.yml
- filename: lightmeter-campaigns-api-openapi.yml
  format: yaml
  label: Lightmeter Campaigns API
  slug: lightmeter-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaigns-api-openapi.yml
- filename: lightmeter-creative-api-openapi.yml
  format: yaml
  label: Lightmeter Creative API
  slug: lightmeter-creative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-creative-api-openapi.yml
- filename: lightmeter-crm-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Crm Integration API
  slug: lightmeter-crm-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-crm-integration-api-openapi.yml
- filename: lightmeter-lead-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Lead Analytics API
  slug: lightmeter-lead-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lead-analytics-api-openapi.yml
- filename: lightmeter-leads-api-openapi.yml
  format: yaml
  label: Lightmeter Leads API
  slug: lightmeter-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-leads-api-openapi.yml
- filename: lightmeter-lens-api-openapi.yml
  format: yaml
  label: Lightmeter Lens API
  slug: lightmeter-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lens-api-openapi.yml
- filename: lightmeter-organization-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Organization Analytics API
  slug: lightmeter-organization-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-organization-analytics-api-openapi.yml
- filename: lightmeter-qualification-api-openapi.yml
  format: yaml
  label: Lightmeter Qualification API
  slug: lightmeter-qualification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-qualification-api-openapi.yml
- filename: lightmeter-reports-api-openapi.yml
  format: yaml
  label: Lightmeter Reports API
  slug: lightmeter-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-reports-api-openapi.yml
- filename: lightmeter-sending-status-api-openapi.yml
  format: yaml
  label: Lightmeter Sending Status API
  slug: lightmeter-sending-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-sending-status-api-openapi.yml
- filename: lightmeter-settings-api-openapi.yml
  format: yaml
  label: Lightmeter Settings API
  slug: lightmeter-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-settings-api-openapi.yml
- filename: lightmeter-slack-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Slack Integration API
  slug: lightmeter-slack-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-slack-integration-api-openapi.yml
- filename: lightmeter-unibox-api-openapi.yml
  format: yaml
  label: Lightmeter Unibox API
  slug: lightmeter-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-unibox-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lightmeter.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 02:04:26 2027 GMT
  host: lightmeter.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lightmeter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightmeter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lightmeter
provider_slug: lightmeter
slug: lightmeter-domain-security
source_filename: lightmeter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightmeter.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:04:26 2027 GMT\n  hsts: false\ndomains:\n- domain: lightmeter.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightmeter/security/lightmeter-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Email
- Email Deliverability
- Sales Outreach
- Cold Email
- Sales Engagement
- MCP
---
