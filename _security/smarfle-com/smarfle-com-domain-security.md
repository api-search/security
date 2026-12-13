---
api_specs:
- filename: smarfle-com-account-api-openapi.yml
  format: yaml
  label: Smarfle Account API
  slug: smarfle-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-account-api-openapi.yml
- filename: smarfle-com-customers-api-openapi.yml
  format: yaml
  label: Smarfle Customers API
  slug: smarfle-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-customers-api-openapi.yml
- filename: smarfle-com-invoices-api-openapi.yml
  format: yaml
  label: Smarfle Invoices API
  slug: smarfle-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-invoices-api-openapi.yml
- filename: smarfle-com-jobs-api-openapi.yml
  format: yaml
  label: Smarfle Jobs API
  slug: smarfle-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-jobs-api-openapi.yml
- filename: smarfle-com-services-api-openapi.yml
  format: yaml
  label: Smarfle Services API
  slug: smarfle-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-services-api-openapi.yml
- filename: smarfle-com-webhooks-api-openapi.yml
  format: yaml
  label: Smarfle Webhooks API
  slug: smarfle-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: smarfle.com
  spf: true
hosts:
- cert_expires: Feb 27 13:50:44 2027 GMT
  host: www.smarfle.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smarfle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smarfle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smarfle
provider_slug: smarfle-com
slug: smarfle-com-domain-security
source_filename: smarfle-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smarfle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:50:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smarfle.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarfle-com/security/smarfle-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Field Service Management
- Invoicing
- Scheduling
---
