---
api_specs:
- filename: getambassador-com-json-api-openapi.yml
  format: yaml
  label: Ambassador JSON API
  slug: getambassador-com-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getambassador-com/openapi/getambassador-com-json-api-openapi.yml
- filename: getambassador-com-oauth-api-openapi.yml
  format: yaml
  label: Ambassador OAuth API
  slug: getambassador-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getambassador-com/openapi/getambassador-com-oauth-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: getambassador.com
  spf: true
hosts:
- cert_expires: Jan 27 19:29:51 2027 GMT
  host: getambassador.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ambassador Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ambassador, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ambassador
provider_slug: getambassador-com
slug: getambassador-com-domain-security
source_filename: getambassador-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getambassador.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:29:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getambassador.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getambassador-com/security/getambassador-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Referral Marketing
- Affiliate Marketing
- Customer Loyalty
- Marketing Automation
- Software-as-a-Service
---
