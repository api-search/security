---
api_specs:
- filename: censys-account-management-api-openapi.yml
  format: yaml
  label: Censys Account Management API
  slug: censys-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-account-management-api-openapi.yml
- filename: censys-adversary-investigation-api-openapi.yml
  format: yaml
  label: Censys Adversary Investigation API
  slug: censys-adversary-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-adversary-investigation-api-openapi.yml
- filename: censys-asset-graphs-api-openapi.yml
  format: yaml
  label: Censys Asset Graphs API
  slug: censys-asset-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-asset-graphs-api-openapi.yml
- filename: censys-assets-api-openapi.yml
  format: yaml
  label: Censys Assets API
  slug: censys-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-assets-api-openapi.yml
- filename: censys-collections-api-openapi.yml
  format: yaml
  label: Censys Collections API
  slug: censys-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-collections-api-openapi.yml
- filename: censys-excluded-assets-api-openapi.yml
  format: yaml
  label: Censys Excluded Assets API
  slug: censys-excluded-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-excluded-assets-api-openapi.yml
- filename: censys-global-data-api-openapi.yml
  format: yaml
  label: Censys Global Data API
  slug: censys-global-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-global-data-api-openapi.yml
- filename: censys-graph-executions-api-openapi.yml
  format: yaml
  label: Censys Graph Executions API
  slug: censys-graph-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-graph-executions-api-openapi.yml
- filename: censys-risks-api-openapi.yml
  format: yaml
  label: Censys Risks API
  slug: censys-risks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-risks-api-openapi.yml
- filename: censys-seeds-api-openapi.yml
  format: yaml
  label: Censys Seeds API
  slug: censys-seeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-seeds-api-openapi.yml
- filename: censys-shards-api-openapi.yml
  format: yaml
  label: Censys Shards API
  slug: censys-shards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-shards-api-openapi.yml
- filename: censys-supply-chain-intelligence-api-openapi.yml
  format: yaml
  label: Censys Supply Chain Intelligence API
  slug: censys-supply-chain-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-supply-chain-intelligence-api-openapi.yml
- filename: censys-tags-and-comments-api-openapi.yml
  format: yaml
  label: Censys Tags and Comments API
  slug: censys-tags-and-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-tags-and-comments-api-openapi.yml
- filename: censys-threat-hunting-api-openapi.yml
  format: yaml
  label: Censys Threat Hunting API
  slug: censys-threat-hunting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-threat-hunting-api-openapi.yml
- filename: censys-exposure-management-api-openapi.yml
  format: yaml
  label: Censys Exposure Management API
  slug: censys-exposure-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-exposure-management-api-openapi.yml
- filename: censys-supplier-risk-api-openapi.yml
  format: yaml
  label: Censys Supplier Risk API
  slug: censys-supplier-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/censys/openapi/censys-supplier-risk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@censys.com"
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issuewild "certainly.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: censys.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - slack
  - stripe
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@censys.io"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: censys.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar 12 16:50:27 2027 GMT
  host: censys.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 18:36:51 2027 GMT
  host: platform.censys.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 07:52:15 2027 GMT
  host: docs.censys.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Censys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Censys, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Censys
provider_slug: censys
slug: censys-domain-security
source_filename: censys-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: censys.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 16:50:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.censys.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 18:36:51 2027 GMT\n  hsts: null\n- host: docs.censys.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 07:52:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: censys.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@censys.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"certainly.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: censys.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@censys.io\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/censys/security/censys-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Internet Intelligence
- Attack Surface Management
- Threat Hunting
- Threat Intelligence
- OSINT
- Internet Scanning
- Certificates
- Asset Discovery
---
