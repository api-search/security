---
api_specs:
- filename: firmsee-com-companies-api-openapi.yml
  format: yaml
  label: Firmsee Companies API
  slug: firmsee-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-companies-api-openapi.yml
- filename: firmsee-com-enrichment-api-openapi.yml
  format: yaml
  label: Firmsee Enrichment API
  slug: firmsee-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-enrichment-api-openapi.yml
- filename: firmsee-com-meta-api-openapi.yml
  format: yaml
  label: Firmsee Meta API
  slug: firmsee-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-meta-api-openapi.yml
- filename: firmsee-com-tenders-api-openapi.yml
  format: yaml
  label: Firmsee Tenders API
  slug: firmsee-com-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-tenders-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  domain: firmsee.com
  spf: true
hosts:
- cert_expires: Feb 23 00:28:24 2027 GMT
  host: firmsee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Firmsee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Firmsee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Firmsee
provider_slug: firmsee-com
slug: firmsee-com-domain-security
source_filename: firmsee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firmsee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:28:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: firmsee.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/firmsee-com/security/firmsee-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Lead Lists
- Financial Data
- Europe
- Company Data
- Public Tenders
- Hiring signals
- Sales Enrichment
- Procurement
- Compliance
- Market Research
---
