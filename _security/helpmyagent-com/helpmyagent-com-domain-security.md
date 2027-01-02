---
api_specs:
- filename: helpmyagent-com-company-api-openapi.yml
  format: yaml
  label: HelpMyAgent Company API
  slug: helpmyagent-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpmyagent-com/openapi/helpmyagent-com-company-api-openapi.yml
- filename: helpmyagent-com-compliance-api-openapi.yml
  format: yaml
  label: HelpMyAgent Compliance API
  slug: helpmyagent-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpmyagent-com/openapi/helpmyagent-com-compliance-api-openapi.yml
- filename: helpmyagent-com-iban-api-openapi.yml
  format: yaml
  label: HelpMyAgent Iban API
  slug: helpmyagent-com-iban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpmyagent-com/openapi/helpmyagent-com-iban-api-openapi.yml
- filename: helpmyagent-com-procurement-api-openapi.yml
  format: yaml
  label: HelpMyAgent Procurement API
  slug: helpmyagent-com-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpmyagent-com/openapi/helpmyagent-com-procurement-api-openapi.yml
- filename: helpmyagent-com-real-estate-api-openapi.yml
  format: yaml
  label: HelpMyAgent Real Estate API
  slug: helpmyagent-com-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpmyagent-com/openapi/helpmyagent-com-real-estate-api-openapi.yml
- filename: helpmyagent-com-vat-api-openapi.yml
  format: yaml
  label: HelpMyAgent Vat API
  slug: helpmyagent-com-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpmyagent-com/openapi/helpmyagent-com-vat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: helpmyagent.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 23:19:04 2027 GMT
  host: helpmyagent.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 23:19:04 2027 GMT
  host: api.helpmyagent.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HelpMyAgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HelpMyAgent, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: HelpMyAgent
provider_slug: helpmyagent-com
slug: helpmyagent-com-domain-security
source_filename: helpmyagent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helpmyagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:19:04 2027 GMT\n  hsts: false\n- host: api.helpmyagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:19:04 2027 GMT\n  hsts: false\ndomains:\n- domain: helpmyagent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helpmyagent-com/security/helpmyagent-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Agents
- Platform
- Automation
---
