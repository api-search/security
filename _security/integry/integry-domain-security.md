---
api_specs:
- filename: integry-apps-api-openapi.yml
  format: yaml
  label: Integry Apps API
  slug: integry-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/integry/openapi/integry-apps-api-openapi.yml
- filename: integry-functions-api-openapi.yml
  format: yaml
  label: Integry Functions API
  slug: integry-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/integry/openapi/integry-functions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: integry.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- host: integry.io
  https: false
  https_record:
    present: false
- cert_expires: Jan 23 17:10:22 2027 GMT
  host: api.integry.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Integry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Integry, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Integry
provider_slug: integry
slug: integry-domain-security
source_filename: integry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: integry.io\n  https_record:\n    present: false\n  https: false\n- host: api.integry.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:10:22 2027 GMT\n  hsts: null\ndomains:\n- domain: integry.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/integry/security/integry-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Embedded iPaaS
- Integration
- Native Integrations
---
