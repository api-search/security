---
api_specs:
- filename: themuse-companies-api-openapi.yml
  format: yaml
  label: The Muse Companies API
  slug: themuse-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themuse/openapi/themuse-companies-api-openapi.yml
- filename: themuse-jobs-api-openapi.yml
  format: yaml
  label: The Muse Jobs API
  slug: themuse-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themuse/openapi/themuse-jobs-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: themuse.com
  spf: true
hosts:
- cert_expires: Feb  4 16:07:59 2027 GMT
  host: www.themuse.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: api-v2.themuse.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Muse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Muse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: The Muse
provider_slug: themuse
slug: themuse-domain-security
source_filename: themuse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.themuse.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:07:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-v2.themuse.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: themuse.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/themuse/security/themuse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Postings
- Job
- Careers
- Recruiting
- Employment
- Company Profiles
- Job Search
- Hiring
- Human Resources
---
