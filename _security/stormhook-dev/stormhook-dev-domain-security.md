---
api_specs:
- filename: stormhook-dev-account-api-openapi.yml
  format: yaml
  label: StormHook Account API
  slug: stormhook-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-account-api-openapi.yml
- filename: stormhook-dev-alerts-api-openapi.yml
  format: yaml
  label: StormHook Alerts API
  slug: stormhook-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-alerts-api-openapi.yml
- filename: stormhook-dev-carriers-api-openapi.yml
  format: yaml
  label: StormHook Carriers API
  slug: stormhook-dev-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-carriers-api-openapi.yml
- filename: stormhook-dev-hail-api-openapi.yml
  format: yaml
  label: StormHook Hail API
  slug: stormhook-dev-hail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-hail-api-openapi.yml
- filename: stormhook-dev-webhooks-api-openapi.yml
  format: yaml
  label: StormHook Webhooks API
  slug: stormhook-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stormhook.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 22:59:28 2027 GMT
  host: stormhook.dev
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
name: StormHook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StormHook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: StormHook
provider_slug: stormhook-dev
slug: stormhook-dev-domain-security
source_filename: stormhook-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stormhook.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:59:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stormhook.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stormhook-dev/security/stormhook-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Weather
- Hail
- Severe Weather
- NOAA
- NWS Alerts
- FMCSA
- Trucking
- Carrier
- Insurance
- Roofing
- Webhook
- MCP
---
