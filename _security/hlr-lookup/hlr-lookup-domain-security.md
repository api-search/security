---
api_specs:
- filename: hlr-lookup-account-api-openapi.yml
  format: yaml
  label: HLR Lookup Account API
  slug: hlr-lookup-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hlr-lookup/openapi/hlr-lookup-account-api-openapi.yml
- filename: hlr-lookup-lookup-api-openapi.yml
  format: yaml
  label: HLR Lookup Lookup API
  slug: hlr-lookup-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hlr-lookup/openapi/hlr-lookup-lookup-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: hlrlookup.com
  spf: true
hosts:
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: www.hlrlookup.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: api.hlrlookup.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HLR Lookup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HLR Lookup, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HLR Lookup
provider_slug: hlr-lookup
slug: hlr-lookup-domain-security
source_filename: hlr-lookup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hlrlookup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\n- host: api.hlrlookup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hlrlookup.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hlr-lookup/security/hlr-lookup-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Telecommunications
- Phone Validation
- Data Services
---
