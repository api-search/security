---
api_specs:
- filename: mindtickle-assethub-api-openapi.yml
  format: yaml
  label: Mindtickle Assethub API
  slug: mindtickle-assethub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-assethub-api-openapi.yml
- filename: mindtickle-public-api-openapi.yml
  format: yaml
  label: Mindtickle Public API
  slug: mindtickle-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-public-api-openapi.yml
- filename: mindtickle-reports-api-openapi.yml
  format: yaml
  label: Mindtickle Reports API
  slug: mindtickle-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-reports-api-openapi.yml
- filename: mindtickle-services-api-openapi.yml
  format: yaml
  label: Mindtickle Services API
  slug: mindtickle-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mindtickle.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun 23 10:26:36 2027 GMT
  host: www.mindtickle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.mindtickle.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api-gateway.callai.www.mindtickle.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api-gateway'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mindtickle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mindtickle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mindtickle
provider_slug: mindtickle
slug: mindtickle-domain-security
source_filename: mindtickle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mindtickle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 10:26:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mindtickle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\n- host: api-gateway.callai.www.mindtickle.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api-gateway'\n  hsts: null\ndomains:\n- domain: mindtickle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mindtickle/security/mindtickle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Enablement
- Revenue Productivity
- Sales Readiness
- Coaching
- Conversation Intelligence
- LMS
- Content Management
- Call AI
- Revenue Intelligence
---
