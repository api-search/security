---
api_specs:
- filename: scanbimlabs-io-auth-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Auth API
  slug: scanbimlabs-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-auth-api-openapi.yml
- filename: scanbimlabs-io-cde-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Cde API
  slug: scanbimlabs-io-cde-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-cde-api-openapi.yml
- filename: scanbimlabs-io-keys-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Keys API
  slug: scanbimlabs-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-keys-api-openapi.yml
- filename: scanbimlabs-io-morpheon-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Morpheon API
  slug: scanbimlabs-io-morpheon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-morpheon-api-openapi.yml
- filename: scanbimlabs-io-zapier-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Zapier API
  slug: scanbimlabs-io-zapier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-zapier-api-openapi.yml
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
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: scanbimlabs.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 20:16:18 2027 GMT
  host: scanbimlabs.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: scanbimlabs-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for scanbimlabs-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: scanbimlabs-io
provider_slug: scanbimlabs-io
slug: scanbimlabs-io-domain-security
source_filename: scanbimlabs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scanbimlabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:16:18 2027 GMT\n  hsts: null\ndomains:\n- domain: scanbimlabs.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scanbimlabs-io/security/scanbimlabs-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
