---
api_specs:
- filename: harbor-compliance-compliance-filings-api-openapi.yml
  format: yaml
  label: Harbor Compliance Filings API
  slug: harbor-compliance-compliance-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor-compliance/openapi/harbor-compliance-compliance-filings-api-openapi.yml
- filename: harbor-compliance-entities-api-openapi.yml
  format: yaml
  label: Harbor Compliance Entities API
  slug: harbor-compliance-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor-compliance/openapi/harbor-compliance-entities-api-openapi.yml
- filename: harbor-compliance-jurisdictions-api-openapi.yml
  format: yaml
  label: Harbor Compliance Jurisdictions API
  slug: harbor-compliance-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor-compliance/openapi/harbor-compliance-jurisdictions-api-openapi.yml
- filename: harbor-compliance-licenses-api-openapi.yml
  format: yaml
  label: Harbor Compliance Licenses API
  slug: harbor-compliance-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor-compliance/openapi/harbor-compliance-licenses-api-openapi.yml
- filename: harbor-compliance-orders-api-openapi.yml
  format: yaml
  label: Harbor Compliance Orders API
  slug: harbor-compliance-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor-compliance/openapi/harbor-compliance-orders-api-openapi.yml
- filename: harbor-compliance-registered-agents-api-openapi.yml
  format: yaml
  label: Harbor Compliance Registered Agents API
  slug: harbor-compliance-registered-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor-compliance/openapi/harbor-compliance-registered-agents-api-openapi.yml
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
  domain: harborcompliance.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: developers.harborcompliance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: www.harborcompliance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: api.harborcompliance.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Harbor Compliance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harbor Compliance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Harbor Compliance
provider_slug: harbor-compliance
slug: harbor-compliance-domain-security
source_filename: harbor-compliance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.harborcompliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.harborcompliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.harborcompliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: harborcompliance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harbor-compliance/security/harbor-compliance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Licensing
- Compliance
- Legal
- Regulatory
---
