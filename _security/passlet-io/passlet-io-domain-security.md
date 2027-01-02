---
api_specs:
- filename: passlet-io-connection-api-openapi.yml
  format: yaml
  label: Passlet Connection API
  slug: passlet-io-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-connection-api-openapi.yml
- filename: passlet-io-passes-api-openapi.yml
  format: yaml
  label: Passlet Passes API
  slug: passlet-io-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-passes-api-openapi.yml
- filename: passlet-io-projects-api-openapi.yml
  format: yaml
  label: Passlet Projects API
  slug: passlet-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-projects-api-openapi.yml
- filename: passlet-io-scans-api-openapi.yml
  format: yaml
  label: Passlet Scans API
  slug: passlet-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-scans-api-openapi.yml
- filename: passlet-io-template-versions-api-openapi.yml
  format: yaml
  label: Passlet Template Versions API
  slug: passlet-io-template-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-template-versions-api-openapi.yml
- filename: passlet-io-templates-api-openapi.yml
  format: yaml
  label: Passlet Templates API
  slug: passlet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-templates-api-openapi.yml
- filename: passlet-io-webhook-events-api-openapi.yml
  format: yaml
  label: Passlet Webhook Events API
  slug: passlet-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhook-events-api-openapi.yml
- filename: passlet-io-webhooks-api-openapi.yml
  format: yaml
  label: Passlet Webhooks API
  slug: passlet-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: passlet.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: passlet.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Passlet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passlet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Passlet
provider_slug: passlet-io
slug: passlet-io-domain-security
source_filename: passlet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passlet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: passlet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passlet-io/security/passlet-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Apple Wallet
- Google Wallet
- Digital Passes
- Loyalty
- Ticketing
- Webhook
- MCP
---
