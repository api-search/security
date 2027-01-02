---
api_specs:
- filename: canarics-com-agents-api-openapi.yml
  format: yaml
  label: canarics-com Agents API
  slug: canarics-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-agents-api-openapi.yml
- filename: canarics-com-callbacks-api-openapi.yml
  format: yaml
  label: canarics-com Callbacks API
  slug: canarics-com-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-callbacks-api-openapi.yml
- filename: canarics-com-calls-api-openapi.yml
  format: yaml
  label: canarics-com Calls API
  slug: canarics-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-calls-api-openapi.yml
- filename: canarics-com-campaigns-api-openapi.yml
  format: yaml
  label: canarics-com Campaigns API
  slug: canarics-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-campaigns-api-openapi.yml
- filename: canarics-com-canarics-api-for-ai-agents-api-openapi.yml
  format: yaml
  label: canarics-com Canarics API For AI Agents API
  slug: canarics-com-canarics-api-for-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-canarics-api-for-ai-agents-api-openapi.yml
- filename: canarics-com-contacts-api-openapi.yml
  format: yaml
  label: canarics-com Contacts API
  slug: canarics-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-contacts-api-openapi.yml
- filename: canarics-com-conversations-api-openapi.yml
  format: yaml
  label: canarics-com Conversations API
  slug: canarics-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-conversations-api-openapi.yml
- filename: canarics-com-demo-call-api-openapi.yml
  format: yaml
  label: canarics-com Demo Call API
  slug: canarics-com-demo-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-demo-call-api-openapi.yml
- filename: canarics-com-mcp-api-openapi.yml
  format: yaml
  label: canarics-com MCP API
  slug: canarics-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-mcp-api-openapi.yml
- filename: canarics-com-me-api-openapi.yml
  format: yaml
  label: canarics-com Me API
  slug: canarics-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-me-api-openapi.yml
- filename: canarics-com-signup-api-openapi.yml
  format: yaml
  label: canarics-com Signup API
  slug: canarics-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-signup-api-openapi.yml
- filename: canarics-com-tools-api-openapi.yml
  format: yaml
  label: canarics-com Tools API
  slug: canarics-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-tools-api-openapi.yml
- filename: canarics-com-upgrade-api-openapi.yml
  format: yaml
  label: canarics-com Upgrade API
  slug: canarics-com-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-upgrade-api-openapi.yml
- filename: canarics-com-usage-api-openapi.yml
  format: yaml
  label: canarics-com Usage API
  slug: canarics-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-usage-api-openapi.yml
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
  domain: canarics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: run.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 14 23:59:59 2027 GMT
  host: canarics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:33:51 2027 GMT
  host: salestick-backend-647994203646.europe-central2.run.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: canarics-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for canarics-com, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: canarics-com
provider_slug: canarics-com
slug: canarics-com-domain-security
source_filename: canarics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: canarics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 23:59:59 2027 GMT\n  hsts: false\n- host: salestick-backend-647994203646.europe-central2.run.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:33:51 2027 GMT\n  hsts: null\ndomains:\n- domain: canarics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: run.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canarics-com/security/canarics-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Voice
- Sales Intelligence
- Enterprise
---
