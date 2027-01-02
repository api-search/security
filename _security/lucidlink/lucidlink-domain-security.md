---
api_specs:
- filename: lucidlink-billing-api-openapi.yml
  format: yaml
  label: LucidLink Billing API
  slug: lucidlink-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidlink/openapi/lucidlink-billing-api-openapi.yml
- filename: lucidlink-domain-api-openapi.yml
  format: yaml
  label: LucidLink Domain API
  slug: lucidlink-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidlink/openapi/lucidlink-domain-api-openapi.yml
- filename: lucidlink-filespace-api-openapi.yml
  format: yaml
  label: LucidLink Filespace API
  slug: lucidlink-filespace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidlink/openapi/lucidlink-filespace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lucidlink.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: www.lucidlink.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:41:38 2027 GMT
  host: support.lucidlink.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.lucidlink.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LucidLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LucidLink, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LucidLink
provider_slug: lucidlink
slug: lucidlink-domain-security
source_filename: lucidlink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lucidlink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: false\n- host: support.lucidlink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:41:38 2027 GMT\n  hsts: null\n- host: api.lucidlink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lucidlink.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lucidlink/security/lucidlink-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud Storage
- File Streaming
- File Collaboration
- Media and Entertainment
- Object Storage
- Developer Platform
- MCP
- AI Agents
- Zero-Knowledge Encryption
---
