---
api_specs:
- filename: tinyfish-automation-api-openapi.yml
  format: yaml
  label: TinyFish Automation API
  slug: tinyfish-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-automation-api-openapi.yml
- filename: tinyfish-runs-api-openapi.yml
  format: yaml
  label: TinyFish Runs API
  slug: tinyfish-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-runs-api-openapi.yml
- filename: tinyfish-tinyfish-browser-api-api-openapi.yml
  format: yaml
  label: TinyFish Browser API
  slug: tinyfish-tinyfish-browser-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-tinyfish-browser-api-api-openapi.yml
- filename: tinyfish-tinyfish-search-api-api-openapi.yml
  format: yaml
  label: TinyFish Search API
  slug: tinyfish-tinyfish-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-tinyfish-search-api-api-openapi.yml
- filename: tinyfish-usage-api-openapi.yml
  format: yaml
  label: TinyFish Usage API
  slug: tinyfish-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-usage-api-openapi.yml
- filename: tinyfish-vault-api-openapi.yml
  format: yaml
  label: TinyFish Vault API
  slug: tinyfish-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-vault-api-openapi.yml
- filename: tinyfish-fetch-api-openapi.yml
  format: yaml
  label: TinyFish Fetch API
  slug: tinyfish-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-fetch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: tinyfish.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 21 17:16:26 2027 GMT
  host: www.tinyfish.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 02:36:44 2027 GMT
  host: docs.tinyfish.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: agent.tinyfish.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TinyFish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TinyFish, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: TinyFish
provider_slug: tinyfish
slug: tinyfish-domain-security
source_filename: tinyfish-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tinyfish.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:16:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tinyfish.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: agent.tinyfish.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tinyfish.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tinyfish/security/tinyfish-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Browser Automation
- Web Scraping
- Search
- MCP
- Data Extraction
---
