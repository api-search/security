---
api_specs:
- filename: b12-labs-capabilities-api-openapi.yml
  format: yaml
  label: b12 Labs Capabilities API
  slug: b12-labs-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-capabilities-api-openapi.yml
- filename: b12-labs-credits-api-openapi.yml
  format: yaml
  label: b12 Labs Credits API
  slug: b12-labs-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-credits-api-openapi.yml
- filename: b12-labs-health-api-openapi.yml
  format: yaml
  label: b12 Labs Health API
  slug: b12-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-health-api-openapi.yml
- filename: b12-labs-ready-api-openapi.yml
  format: yaml
  label: b12 Labs Ready API
  slug: b12-labs-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-ready-api-openapi.yml
- filename: b12-labs-route-searches-api-openapi.yml
  format: yaml
  label: b12 Labs Route Searches API
  slug: b12-labs-route-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-route-searches-api-openapi.yml
- filename: b12-labs-synthesis-campaigns-api-openapi.yml
  format: yaml
  label: b12 Labs Synthesis Campaigns API
  slug: b12-labs-synthesis-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-synthesis-campaigns-api-openapi.yml
- filename: b12-labs-usage-api-openapi.yml
  format: yaml
  label: b12 Labs Usage API
  slug: b12-labs-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: b12-labs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 07:04:11 2027 GMT
  host: b12-labs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 22:41:40 2027 GMT
  host: api.b12-labs.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: b12 Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for b12 Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: b12 Labs
provider_slug: b12-labs
slug: b12-labs-domain-security
source_filename: b12-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: b12-labs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 07:04:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.b12-labs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:41:40 2027 GMT\n  hsts: null\ndomains:\n- domain: b12-labs.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/b12-labs/security/b12-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Chemistry
- Lab Automation
- Drug Discovery
---
