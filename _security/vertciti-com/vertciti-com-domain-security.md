---
api_specs:
- filename: vertciti-com-v2-committee-api-openapi.yml
  format: yaml
  label: vertciti v2 · committee API
  slug: wimse-http-signature-test-vectors
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-committee-api-openapi.yml
- filename: vertciti-com-v2-deals-api-openapi.yml
  format: yaml
  label: vertciti v2 · deals API
  slug: vertciti-com-v2-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-deals-api-openapi.yml
- filename: vertciti-com-v2-documents-api-openapi.yml
  format: yaml
  label: vertciti v2 · documents API
  slug: vertciti-com-v2-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-documents-api-openapi.yml
- filename: vertciti-com-v2-intake-exports-api-openapi.yml
  format: yaml
  label: vertciti v2 · intake & exports API
  slug: vertciti-com-v2-intake-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-intake-exports-api-openapi.yml
- filename: vertciti-com-v2-portfolio-api-openapi.yml
  format: yaml
  label: vertciti v2 · portfolio API
  slug: vertciti-com-v2-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-portfolio-api-openapi.yml
- filename: vertciti-com-v2-underwriting-api-openapi.yml
  format: yaml
  label: vertciti v2 · underwriting API
  slug: vertciti-com-v2-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-underwriting-api-openapi.yml
- filename: vertciti-com-v2-admin-api-openapi.yml
  format: yaml
  label: vertciti v2 · admin API
  slug: vertciti-com-v2-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-admin-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vertciti.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb  2 19:14:27 2027 GMT
  host: vertciti.com
  hsts: true
  hsts_max_age: 63072000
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
name: vertciti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vertciti, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: vertciti
provider_slug: vertciti-com
slug: vertciti-com-domain-security
source_filename: vertciti-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vertciti.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:14:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vertciti.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertciti-com/security/vertciti-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agent Authorization
- WIMSE
- HTTP Message Signatures
- Test Vectors
- Verification
- Open Source
---
