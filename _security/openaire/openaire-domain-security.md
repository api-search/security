---
api_specs:
- filename: openaire-broker-api-openapi.yml
  format: yaml
  label: OpenAIRE Broker API
  slug: openaire-broker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-broker-api-openapi.yml
- filename: openaire-oidc-api-openapi.yml
  format: yaml
  label: OpenAIRE Oidc API
  slug: openaire-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-oidc-api-openapi.yml
- filename: openaire-openaire-api-api-openapi.yml
  format: yaml
  label: OpenAIRE OpenAIRE API
  slug: openaire-openaire-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-openaire-api-api-openapi.yml
- filename: openaire-skg-if-api-openapi.yml
  format: yaml
  label: OpenAIRE Skg If API
  slug: openaire-skg-if-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-skg-if-api-openapi.yml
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
  domain: openaire.eu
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
- cert_expires: Jan 19 15:12:37 2027 GMT
  host: www.openaire.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 21:16:42 2027 GMT
  host: graph.openaire.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 17:52:15 2027 GMT
  host: aai.openaire.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenAIRE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenAIRE, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenAIRE
provider_slug: openaire
slug: openaire-domain-security
source_filename: openaire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openaire.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:12:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: graph.openaire.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:16:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aai.openaire.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 16 17:52:15 2027 GMT\n  hsts: null\ndomains:\n- domain: openaire.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openaire/security/openaire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Science
- Research Infrastructure
- Europe
- Services
---
