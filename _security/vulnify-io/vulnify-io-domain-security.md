---
api_specs:
- filename: vulnify-io-email-api-openapi.yml
  format: yaml
  label: Vulnify Email API
  slug: vulnify-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-email-api-openapi.yml
- filename: vulnify-io-machine-api-api-openapi.yml
  format: yaml
  label: Vulnify Machine API
  slug: vulnify-io-machine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-machine-api-api-openapi.yml
- filename: vulnify-io-oauth-api-openapi.yml
  format: yaml
  label: Vulnify OAuth API
  slug: vulnify-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-oauth-api-openapi.yml
- filename: vulnify-io-public-api-openapi.yml
  format: yaml
  label: Vulnify Public API
  slug: vulnify-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vulnify.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: vulnify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 18:35:42 2027 GMT
  host: docs.vulnify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 16:54:31 2027 GMT
  host: api.vulnify.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vulnify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vulnify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vulnify
provider_slug: vulnify-io
slug: vulnify-io-domain-security
source_filename: vulnify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vulnify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vulnify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:35:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vulnify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:54:31 2027 GMT\n  hsts: null\ndomains:\n- domain: vulnify.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vulnify-io/security/vulnify-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Security
- Authorization
- Runtime
- Platform
---
