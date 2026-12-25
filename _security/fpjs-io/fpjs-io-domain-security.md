---
api_specs:
- filename: fpjs-io-api-keys-api-openapi.yml
  format: yaml
  label: Fingerprint API Keys API
  slug: fpjs-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-api-keys-api-openapi.yml
- filename: fpjs-io-edge-api-openapi.yml
  format: yaml
  label: Fingerprint Edge API
  slug: fpjs-io-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-edge-api-openapi.yml
- filename: fpjs-io-encryption-keys-api-openapi.yml
  format: yaml
  label: Fingerprint Encryption Keys API
  slug: fpjs-io-encryption-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-encryption-keys-api-openapi.yml
- filename: fpjs-io-environments-api-openapi.yml
  format: yaml
  label: Fingerprint Environments API
  slug: fpjs-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-environments-api-openapi.yml
- filename: fpjs-io-events-api-openapi.yml
  format: yaml
  label: Fingerprint Events API
  slug: fpjs-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-events-api-openapi.yml
- filename: fpjs-io-filtering-rules-api-openapi.yml
  format: yaml
  label: Fingerprint Filtering Rules API
  slug: fpjs-io-filtering-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-filtering-rules-api-openapi.yml
- filename: fpjs-io-fingerprint-api-openapi.yml
  format: yaml
  label: Fingerprint Fingerprint API
  slug: fpjs-io-fingerprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-fingerprint-api-openapi.yml
- filename: fpjs-io-health-api-openapi.yml
  format: yaml
  label: Fingerprint Health API
  slug: fpjs-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-health-api-openapi.yml
- filename: fpjs-io-labels-api-openapi.yml
  format: yaml
  label: Fingerprint Labels API
  slug: fpjs-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-labels-api-openapi.yml
- filename: fpjs-io-marketplace-vercel-api-openapi.yml
  format: yaml
  label: Fingerprint Marketplace Vercel API
  slug: fpjs-io-marketplace-vercel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-marketplace-vercel-api-openapi.yml
- filename: fpjs-io-subdomains-api-openapi.yml
  format: yaml
  label: Fingerprint Subdomains API
  slug: fpjs-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-subdomains-api-openapi.yml
- filename: fpjs-io-visitors-api-openapi.yml
  format: yaml
  label: Fingerprint Visitors API
  slug: fpjs-io-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-visitors-api-openapi.yml
- filename: fpjs-io-webhook-rules-api-openapi.yml
  format: yaml
  label: Fingerprint Webhook Rules API
  slug: fpjs-io-webhook-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-webhook-rules-api-openapi.yml
- filename: fpjs-io-webhooks-api-openapi.yml
  format: yaml
  label: Fingerprint Webhooks API
  slug: fpjs-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fingerprint.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - notion
hosts:
- cert_expires: Jan 26 03:53:35 2027 GMT
  host: fingerprint.com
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
name: Fingerprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fingerprint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fingerprint
provider_slug: fpjs-io
slug: fpjs-io-domain-security
source_filename: fpjs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fingerprint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:53:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fingerprint.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fpjs-io/security/fpjs-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Device Intelligence
- Fraud Prevention
- Browser Fingerprinting
- Bot Detection
- Identity
- Security
- Mobile SDK
---
