---
api_specs:
- filename: trinetx-consumption-api-openapi.yml
  format: yaml
  label: TriNetX Consumption API
  slug: trinetx-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-consumption-api-openapi.yml
- filename: trinetx-help-agent-api-openapi.yml
  format: yaml
  label: TriNetX Help Agent API
  slug: trinetx-help-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-help-agent-api-openapi.yml
- filename: trinetx-networks-api-openapi.yml
  format: yaml
  label: TriNetX Networks API
  slug: trinetx-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-networks-api-openapi.yml
- filename: trinetx-queries-api-openapi.yml
  format: yaml
  label: TriNetX Queries API
  slug: trinetx-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-queries-api-openapi.yml
- filename: trinetx-quota-api-openapi.yml
  format: yaml
  label: TriNetX Quota API
  slug: trinetx-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-quota-api-openapi.yml
- filename: trinetx-studies-api-openapi.yml
  format: yaml
  label: TriNetX Studies API
  slug: trinetx-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-studies-api-openapi.yml
- filename: trinetx-terms-api-openapi.yml
  format: yaml
  label: TriNetX Terms API
  slug: trinetx-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-terms-api-openapi.yml
- filename: trinetx-users-api-openapi.yml
  format: yaml
  label: TriNetX Users API
  slug: trinetx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trinetx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - slack
hosts:
- cert_expires: Feb 19 18:59:54 2027 GMT
  host: trinetx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TriNetX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TriNetX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TriNetX
provider_slug: trinetx
slug: trinetx-domain-security
source_filename: trinetx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trinetx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:59:54 2027 GMT\n  hsts: false\ndomains:\n- domain: trinetx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trinetx/security/trinetx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real-World Data
- Healthcare Analytics
- Pharma Research
- Academic Research
- Clinical Data Network
---
