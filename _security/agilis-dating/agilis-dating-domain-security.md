---
api_specs:
- filename: agilis-dating-offers-api-openapi.yml
  format: yaml
  label: 'Agilis Advertising API: Offers'
  slug: agilis-dating-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilis-dating/openapi/agilis-dating-offers-api-openapi.yml
- filename: agilis-dating-events-api-openapi.yml
  format: yaml
  label: 'Agilis Advertising API: Events'
  slug: agilis-dating-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilis-dating/openapi/agilis-dating-events-api-openapi.yml
- filename: agilis-dating-webhooks-api-openapi.yml
  format: yaml
  label: 'Agilis Advertising API: Webhooks'
  slug: agilis-dating-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilis-dating/openapi/agilis-dating-webhooks-api-openapi.yml
- filename: agilis-dating-reference-api-openapi.yml
  format: yaml
  label: 'Agilis Advertising API: Reference'
  slug: agilis-dating-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilis-dating/openapi/agilis-dating-reference-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:help@agilis.dating"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: agilis.dating
  spf: true
hosts:
- cert_expires: Jan 23 17:43:52 2027 GMT
  host: www.agilis.dating
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 17:43:52 2027 GMT
  host: adportal.agilis.dating
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 17:43:52 2027 GMT
  host: ads.agilis.dating
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agilis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agilis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Agilis
provider_slug: agilis-dating
slug: agilis-dating-domain-security
source_filename: agilis-dating-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agilis.dating\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:43:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: adportal.agilis.dating\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:43:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ads.agilis.dating\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:43:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agilis.dating\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:help@agilis.dating\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agilis-dating/security/agilis-dating-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Dating
- Advertising
- Free
- United Kingdom
- Advertising API
- Webhook
- MCP
- SDK
---
