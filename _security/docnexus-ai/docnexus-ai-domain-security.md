---
api_specs:
- filename: docnexus-ai-provider-profile-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v2 API
  slug: docnexus-ai-provider-profile-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v2-api-openapi.yml
- filename: docnexus-ai-provider-profile-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v3 API
  slug: docnexus-ai-provider-profile-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v3-api-openapi.yml
- filename: docnexus-ai-provider-search-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v2 API
  slug: docnexus-ai-provider-search-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v2-api-openapi.yml
- filename: docnexus-ai-provider-search-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v3 API
  slug: docnexus-ai-provider-search-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v3-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docnexus.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 10 16:00:23 2027 GMT
  host: docnexus.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DocNexus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocNexus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DocNexus
provider_slug: docnexus-ai
slug: docnexus-ai-domain-security
source_filename: docnexus-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docnexus.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:00:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docnexus.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docnexus-ai/security/docnexus-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Life Sciences
- Real-World Data
- Artificial Intelligence
- Healthcare Providers
- Claims Data
- MCP
---
