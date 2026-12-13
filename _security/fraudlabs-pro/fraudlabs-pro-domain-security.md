---
api_specs:
- filename: fraudlabs-pro-order-api-openapi.yml
  format: yaml
  label: FraudLabs Pro Order API
  slug: fraudlabs-pro-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraudlabs-pro/openapi/fraudlabs-pro-order-api-openapi.yml
- filename: fraudlabs-pro-verification-api-openapi.yml
  format: yaml
  label: FraudLabs Pro Verification API
  slug: fraudlabs-pro-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraudlabs-pro/openapi/fraudlabs-pro-verification-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: fraudlabspro.com
  spf: true
hosts:
- cert_expires: Jan 11 23:59:59 2027 GMT
  host: www.fraudlabspro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 29 13:16:03 2027 GMT
  host: api.fraudlabspro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 29 00:20:25 2027 GMT
  host: mcp.fraudlabspro.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FraudLabs Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FraudLabs Pro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FraudLabs Pro
provider_slug: fraudlabs-pro
slug: fraudlabs-pro-domain-security
source_filename: fraudlabs-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fraudlabspro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 23:59:59 2027 GMT\n  hsts: false\n- host: api.fraudlabspro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 13:16:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.fraudlabspro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 00:20:25 2027 GMT\n  hsts: null\ndomains:\n- domain: fraudlabspro.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fraudlabs-pro/security/fraudlabs-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Fraud Prevention
- E-Commerce
- Payments
- Risk Scoring
- SMS Verification
- Public APIs
---
