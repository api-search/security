---
api_specs:
- filename: svgai-org-account-api-openapi.yml
  format: yaml
  label: SVG AI Account API
  slug: svgai-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-account-api-openapi.yml
- filename: svgai-org-generation-api-openapi.yml
  format: yaml
  label: SVG AI Generation API
  slug: svgai-org-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-generation-api-openapi.yml
- filename: svgai-org-vectorization-api-openapi.yml
  format: yaml
  label: SVG AI Vectorization API
  slug: svgai-org-vectorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-vectorization-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: svgai.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 02:25:54 2027 GMT
  host: svgai.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 02:38:54 2027 GMT
  host: www.svgai.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SVG AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SVG AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SVG AI
provider_slug: svgai-org
slug: svgai-org-domain-security
source_filename: svgai-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svgai.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.svgai.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:38:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: svgai.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svgai-org/security/svgai-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- SVG
- Graphics
- Generator
---
