---
api_specs:
- filename: windsurf-cascadeanalytics-api-openapi.yml
  format: yaml
  label: Windsurf CascadeAnalytics API
  slug: windsurf-cascadeanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windsurf/openapi/windsurf-cascadeanalytics-api-openapi.yml
- filename: windsurf-creditbalance-api-openapi.yml
  format: yaml
  label: Windsurf CreditBalance API
  slug: windsurf-creditbalance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windsurf/openapi/windsurf-creditbalance-api-openapi.yml
- filename: windsurf-customanalytics-api-openapi.yml
  format: yaml
  label: Windsurf CustomAnalytics API
  slug: windsurf-customanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windsurf/openapi/windsurf-customanalytics-api-openapi.yml
- filename: windsurf-usageconfiguration-api-openapi.yml
  format: yaml
  label: Windsurf UsageConfiguration API
  slug: windsurf-usageconfiguration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windsurf/openapi/windsurf-usageconfiguration-api-openapi.yml
- filename: windsurf-user-analytics-api-openapi.yml
  format: yaml
  label: Windsurf User Analytics API
  slug: windsurf-user-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windsurf/openapi/windsurf-user-analytics-api-openapi.yml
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
  domain: devin.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: windsurf.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 11 12:22:33 2027 GMT
  host: devin.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 06:31:14 2027 GMT
  host: windsurf.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 06:14:40 2027 GMT
  host: server.codeium.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Windsurf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Windsurf, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Windsurf
provider_slug: windsurf
slug: windsurf-domain-security
source_filename: windsurf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: devin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:22:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: windsurf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:31:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: server.codeium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:14:40 2027 GMT\n  hsts: null\ndomains:\n- domain: devin.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: windsurf.com\n  dnssec:\
  \ true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/windsurf/security/windsurf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Developer Tools
- Code Editor
- Agents
- Cascade
- IDE
- MCP
---
