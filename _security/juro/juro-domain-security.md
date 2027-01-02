---
api_specs:
- filename: juro-contracts-api-openapi.yml
  format: yaml
  label: Juro Contracts API
  slug: juro-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juro/openapi/juro-contracts-api-openapi.yml
- filename: juro-health-api-openapi.yml
  format: yaml
  label: Juro Health API
  slug: juro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juro/openapi/juro-health-api-openapi.yml
- filename: juro-signatures-api-openapi.yml
  format: yaml
  label: Juro Signatures API
  slug: juro-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juro/openapi/juro-signatures-api-openapi.yml
- filename: juro-templates-api-openapi.yml
  format: yaml
  label: Juro Templates API
  slug: juro-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juro/openapi/juro-templates-api-openapi.yml
- filename: juro-webhooks-api-openapi.yml
  format: yaml
  label: Juro Webhooks API
  slug: juro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juro/openapi/juro-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: juro.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Jan 26 10:55:29 2027 GMT
  host: juro.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 09:18:02 2027 GMT
  host: api-docs.juro.com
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
- cert_expires: Jun 21 09:18:02 2027 GMT
  host: api.juro.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Juro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Juro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Juro
provider_slug: juro
slug: juro-domain-security
source_filename: juro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: juro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:55:29 2027 GMT\n  hsts: false\n- host: api-docs.juro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 09:18:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.juro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 09:18:02 2027 GMT\n  hsts: null\ndomains:\n- domain: juro.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\
  \n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/juro/security/juro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Contract Management
- Contract Lifecycle Management
- Contract Automation
- Legal
- Legal Tech
- E-Signature
- Contracts
---
