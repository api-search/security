---
api_specs:
- filename: qr-manager-ai-analytics-api-openapi.yml
  format: yaml
  label: QR Manager Analytics API
  slug: qr-manager-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-analytics-api-openapi.yml
- filename: qr-manager-ai-folders-api-openapi.yml
  format: yaml
  label: QR Manager Folders API
  slug: qr-manager-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-folders-api-openapi.yml
- filename: qr-manager-ai-notifications-api-openapi.yml
  format: yaml
  label: QR Manager Notifications API
  slug: qr-manager-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-notifications-api-openapi.yml
- filename: qr-manager-ai-qr-codes-api-openapi.yml
  format: yaml
  label: QR Manager QR Codes API
  slug: qr-manager-ai-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-qr-codes-api-openapi.yml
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
  domain: qr-manager.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 14:08:05 2027 GMT
  host: qr-manager.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QR Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QR Manager, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: QR Manager
provider_slug: qr-manager-ai
slug: qr-manager-ai-domain-security
source_filename: qr-manager-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qr-manager.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:08:05 2027 GMT\n  hsts: false\ndomains:\n- domain: qr-manager.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qr-manager-ai/security/qr-manager-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
