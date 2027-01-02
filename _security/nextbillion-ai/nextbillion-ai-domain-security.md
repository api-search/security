---
api_specs:
- filename: nextbillion-ai-directions-api-openapi.yml
  format: yaml
  label: NextBillion.ai Directions API
  slug: nextbillion-ai-directions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-directions-api-openapi.yml
- filename: nextbillion-ai-distancematrix-api-openapi.yml
  format: yaml
  label: NextBillion.ai Distancematrix API
  slug: nextbillion-ai-distancematrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-distancematrix-api-openapi.yml
- filename: nextbillion-ai-hos-api-openapi.yml
  format: yaml
  label: NextBillion.ai Hos API
  slug: nextbillion-ai-hos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-hos-api-openapi.yml
- filename: nextbillion-ai-isochrone-api-openapi.yml
  format: yaml
  label: NextBillion.ai Isochrone API
  slug: nextbillion-ai-isochrone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-isochrone-api-openapi.yml
- filename: nextbillion-ai-mdm-api-openapi.yml
  format: yaml
  label: NextBillion.ai Mdm API
  slug: nextbillion-ai-mdm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-mdm-api-openapi.yml
- filename: nextbillion-ai-navigation-api-openapi.yml
  format: yaml
  label: NextBillion.ai Navigation API
  slug: nextbillion-ai-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-navigation-api-openapi.yml
- filename: nextbillion-ai-optimization-api-openapi.yml
  format: yaml
  label: NextBillion.ai Optimization API
  slug: nextbillion-ai-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbillion-ai/openapi/nextbillion-ai-optimization-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nextbillion.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nextbillion.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 20 03:36:40 2027 GMT
  host: nextbillion.ai
  hsts: true
  hsts_max_age: 15724800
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
- cert_expires: Jan 16 22:48:54 2027 GMT
  host: docs.nextbillion.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:03:04 2027 GMT
  host: api.nextbillion.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NextBillion.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NextBillion.ai, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NextBillion.ai
provider_slug: nextbillion-ai
slug: nextbillion-ai-domain-security
source_filename: nextbillion-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nextbillion.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:36:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.nextbillion.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 22:48:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nextbillion.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:03:04 2027 GMT\n  hsts: null\ndomains:\n- domain: nextbillion.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nextbillion.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextbillion-ai/security/nextbillion-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Routing
- Logistics
- Artificial Intelligence
- Mapping
---
