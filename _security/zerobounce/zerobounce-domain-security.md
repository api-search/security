---
api_specs:
- filename: zerobounce-openapi.yml
  format: yaml
  label: ZeroBounce Email Validation API
  slug: email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerobounce/openapi/zerobounce-openapi.yml
- filename: zerobounce-validation-api-openapi.yml
  format: yaml
  label: ZeroBounce Validate Email Plugin API (legacy)
  slug: zerobounce-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerobounce/openapi/zerobounce-validation-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: zerobounce.net
  spf: true
hosts:
- cert_expires: Dec 19 19:59:26 2026 GMT
  host: www.zerobounce.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 19 19:59:26 2026 GMT
  host: api.zerobounce.net
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 19 19:59:26 2026 GMT
  host: api-us.zerobounce.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZeroBounce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroBounce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ZeroBounce
provider_slug: zerobounce
slug: zerobounce-domain-security
source_filename: zerobounce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zerobounce.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 19:59:26 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zerobounce.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 19:59:26 2026 GMT\n  hsts: null\n- host: api-us.zerobounce.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 19:59:26 2026 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: zerobounce.net\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerobounce/security/zerobounce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email Verification
- Email Deliverability
- Marketing
- Lead Scoring
- Anti-Spam
- Data Quality
- Email Finder
- Deliverability Monitoring
- DMARC
- Email
---
