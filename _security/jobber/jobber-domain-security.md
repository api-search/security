---
api_specs:
- filename: jobber-graph-ql-api-openapi.yml
  format: yaml
  label: Jobber Graph QL API
  slug: jobber-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobber/openapi/jobber-graph-ql-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: getjobber.com
  spf: true
hosts:
- cert_expires: Feb 22 17:41:57 2027 GMT
  host: www.getjobber.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 22:30:03 2027 GMT
  host: getjobber.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 02:00:49 2027 GMT
  host: developer.getjobber.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jobber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jobber, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jobber
provider_slug: jobber
slug: jobber-domain-security
source_filename: jobber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getjobber.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 17:41:57 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: getjobber.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:30:03 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developer.getjobber.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: getjobber.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jobber/security/jobber-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Home Service
- Scheduling
- Quoting
- Invoicing
- Dispatching
- Mobile Workforce
- CRM
- Software-as-a-Service
- GraphQL
- Canada
---
