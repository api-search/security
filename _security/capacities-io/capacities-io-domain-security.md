---
api_specs:
- filename: capacities-io-blocks-api-openapi.yml
  format: yaml
  label: Capacities Blocks API
  slug: capacities-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capacities-io/openapi/capacities-io-blocks-api-openapi.yml
- filename: capacities-io-object-api-openapi.yml
  format: yaml
  label: Capacities Object API
  slug: capacities-io-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capacities-io/openapi/capacities-io-object-api-openapi.yml
- filename: capacities-io-objects-api-openapi.yml
  format: yaml
  label: Capacities Objects API
  slug: capacities-io-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capacities-io/openapi/capacities-io-objects-api-openapi.yml
- filename: capacities-io-space-api-openapi.yml
  format: yaml
  label: Capacities Space API
  slug: capacities-io-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capacities-io/openapi/capacities-io-space-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: capacities.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - google
  - openai
hosts:
- cert_expires: Feb  6 21:07:18 2027 GMT
  host: capacities.io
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
- cert_expires: Feb 26 00:04:00 2027 GMT
  host: developers.capacities.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:02:00 2027 GMT
  host: api.capacities.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Capacities Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capacities, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Capacities
provider_slug: capacities-io
slug: capacities-io-domain-security
source_filename: capacities-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capacities.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:07:18 2027 GMT\n  hsts: null\n- host: developers.capacities.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 00:04:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.capacities.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:02:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: capacities.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"\
  pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capacities-io/security/capacities-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Knowledge Management
- Note Taking
- Productivity
- Cross-Platform
- Collaboration
---
