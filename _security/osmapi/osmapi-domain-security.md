---
api_specs:
- filename: osmapi-messages-api-openapi.yml
  format: yaml
  label: osmAPI Messages API
  slug: osmapi-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmapi/openapi/osmapi-messages-api-openapi.yml
- filename: osmapi-models-api-openapi.yml
  format: yaml
  label: osmAPI Models API
  slug: osmapi-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmapi/openapi/osmapi-models-api-openapi.yml
- filename: osmapi-osmapi-health-api-api-openapi.yml
  format: yaml
  label: osmAPI Health API
  slug: osmapi-osmapi-health-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmapi/openapi/osmapi-osmapi-health-api-api-openapi.yml
- filename: osmapi-chat-completions-api-openapi.yml
  format: yaml
  label: osmAPI Chat Completions API
  slug: osmapi-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmapi/openapi/osmapi-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: osmapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 11:17:40 2027 GMT
  host: osmapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: www.osmapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- host: docs.osmapi.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: osmAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for osmAPI, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: osmAPI
provider_slug: osmapi
slug: osmapi-domain-security
source_filename: osmapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: osmapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:17:40 2027 GMT\n  hsts: null\n- host: www.osmapi.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: docs.osmapi.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: osmapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osmapi/security/osmapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Anthropic
- Gateways
- LLM
- OpenAI
- Routing
---
