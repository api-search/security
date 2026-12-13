---
api_specs:
- filename: state-farm-coverage-api-openapi.yml
  format: yaml
  label: State Farm Coverage API
  slug: state-farm-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/state-farm/openapi/state-farm-coverage-api-openapi.yml
- filename: state-farm-policies-api-openapi.yml
  format: yaml
  label: State Farm Policies API
  slug: state-farm-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/state-farm/openapi/state-farm-policies-api-openapi.yml
- filename: state-farm-quotes-api-openapi.yml
  format: yaml
  label: State Farm Quotes API
  slug: state-farm-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/state-farm/openapi/state-farm-quotes-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "entrust.net"
  - 0 iodef "home.et-domains.399n00@statefarm.com"
  - 0 issue "pki.goog"
  - 0 issuewild "ssladmin.microsoft.com"
  - 0 issuewild "microsoft.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: statefarm.com
  spf: true
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: www.statefarm.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: developer.statefarm.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: api.statefarm.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: State Farm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for State Farm, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: State Farm
provider_slug: state-farm
slug: state-farm-domain-security
source_filename: state-farm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.statefarm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developer.statefarm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\n- host: api.statefarm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: statefarm.com\n  dnssec: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 iodef \"home.et-domains.399n00@statefarm.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"ssladmin.microsoft.com\"\n  - 0 issuewild \"microsoft.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/state-farm/security/state-farm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Mortgage
- Auto Insurance
- Vehicles
- Embedded Insurance
- B2B
- Property and Casualty
---
