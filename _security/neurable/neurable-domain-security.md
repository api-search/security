---
api_specs:
- filename: neurable-core-api-openapi.yml
  format: yaml
  label: Neurable Core API
  slug: neurable-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurable/openapi/neurable-core-api-openapi.yml
- filename: neurable-oidc-api-openapi.yml
  format: yaml
  label: Neurable OIDC API
  slug: neurable-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurable/openapi/neurable-oidc-api-openapi.yml
- filename: neurable-open-api-openapi.yml
  format: yaml
  label: Neurable Open API
  slug: neurable-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurable/openapi/neurable-open-api-openapi.yml
- filename: neurable-protected-api-openapi.yml
  format: yaml
  label: Neurable Protected API
  slug: neurable-protected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurable/openapi/neurable-protected-api-openapi.yml
- filename: neurable-oauth-api-openapi.yml
  format: yaml
  label: Neurable O Auth API
  slug: neurable-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurable/openapi/neurable-oauth-api-openapi.yml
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
  domain: neurable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 07:51:39 2027 GMT
  host: www.neurable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 17:15:50 2027 GMT
  host: analytics-service.neurable.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Neurable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neurable, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Neurable
provider_slug: neurable
slug: neurable-domain-security
source_filename: neurable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neurable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:51:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: analytics-service.neurable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:15:50 2027 GMT\n  hsts: null\ndomains:\n- domain: neurable.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neurable/security/neurable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Neurotechnology
- Brain-Computer Interface
- EEG
- Neuroscience
- Wearables
- biosignals
- Hardware
- Consumer Electronics
- Research Tools
- Cognitive Analytics
- Health Data
- OAuth
- Authentication
---
