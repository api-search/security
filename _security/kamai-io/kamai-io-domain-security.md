---
api_specs:
- filename: kamai-io-blueprints-actions-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Actions API
  slug: kamai-io-blueprints-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-actions-api-openapi.yml
- filename: kamai-io-blueprints-api-openapi.yml
  format: yaml
  label: Kamai Blueprints API
  slug: kamai-io-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-api-openapi.yml
- filename: kamai-io-blueprints-drawing-text-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Drawing text API
  slug: kamai-io-blueprints-drawing-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-drawing-text-api-openapi.yml
- filename: kamai-io-blueprints-files-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Files API
  slug: kamai-io-blueprints-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-files-api-openapi.yml
- filename: kamai-io-blueprints-markups-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Markups API
  slug: kamai-io-blueprints-markups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-markups-api-openapi.yml
- filename: kamai-io-conversations-api-openapi.yml
  format: yaml
  label: Kamai Conversations API
  slug: kamai-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-conversations-api-openapi.yml
- filename: kamai-io-messages-api-openapi.yml
  format: yaml
  label: Kamai Messages API
  slug: kamai-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-messages-api-openapi.yml
- filename: kamai-io-projects-api-openapi.yml
  format: yaml
  label: Kamai Projects API
  slug: kamai-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-projects-api-openapi.yml
- filename: kamai-io-projects-jobs-api-openapi.yml
  format: yaml
  label: Kamai Projects / Jobs API
  slug: kamai-io-projects-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-projects-jobs-api-openapi.yml
- filename: kamai-io-turns-api-openapi.yml
  format: yaml
  label: Kamai Turns API
  slug: kamai-io-turns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-turns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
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
  dnssec: true
  dnssec_validated: true
  domain: kamai.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 02:12:09 2027 GMT
  host: kamai.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 21 06:36:37 2027 GMT
  host: api.kamai.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kamai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kamai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kamai
provider_slug: kamai-io
slug: kamai-io-domain-security
source_filename: kamai-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kamai.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:12:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kamai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 06:36:37 2027 GMT\n  hsts: null\ndomains:\n- domain: kamai.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kamai-io/security/kamai-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Construction
- Artificial Intelligence
- Blueprint Extraction
- Takeoff
- Estimation
- RFI extraction
- Submittal review
- Spec review
---
