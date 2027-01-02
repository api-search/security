---
api_specs:
- filename: relay-app-runs-api-openapi.yml
  format: yaml
  label: Relay App Runs API
  slug: relay-app-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relay-app/openapi/relay-app-runs-api-openapi.yml
- filename: relay-app-webhooks-api-openapi.yml
  format: yaml
  label: Relay App Webhooks API
  slug: relay-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relay-app/openapi/relay-app-webhooks-api-openapi.yml
- filename: relay-app-workflows-api-openapi.yml
  format: yaml
  label: Relay App Workflows API
  slug: relay-app-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relay-app/openapi/relay-app-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: relay.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 14:17:18 2027 GMT
  host: www.relay.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 17:09:48 2027 GMT
  host: docs.relay.app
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
- host: api.relay.app
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Relay App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relay App, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Relay App
provider_slug: relay-app
slug: relay-app-domain-security
source_filename: relay-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.relay.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:17:18 2027 GMT\n  hsts: false\n- host: docs.relay.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:09:48 2027 GMT\n  hsts: false\n- host: api.relay.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: relay.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relay-app/security/relay-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automation
- Workflows
- Integration
- No-Code
- Artificial Intelligence
- Webhook
- Workflow Automation
---
