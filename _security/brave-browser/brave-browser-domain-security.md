---
api_specs:
- filename: brave-browser-images-api-openapi.yml
  format: yaml
  label: Brave Images API
  slug: brave-browser-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-images-api-openapi.yml
- filename: brave-browser-local-api-openapi.yml
  format: yaml
  label: Brave Local API
  slug: brave-browser-local-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-local-api-openapi.yml
- filename: brave-browser-news-api-openapi.yml
  format: yaml
  label: Brave News API
  slug: brave-browser-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-news-api-openapi.yml
- filename: brave-browser-suggest-api-openapi.yml
  format: yaml
  label: Brave Suggest API
  slug: brave-browser-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-suggest-api-openapi.yml
- filename: brave-browser-summarizer-api-openapi.yml
  format: yaml
  label: Brave Summarizer API
  slug: brave-browser-summarizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-summarizer-api-openapi.yml
- filename: brave-browser-videos-api-openapi.yml
  format: yaml
  label: Brave Videos API
  slug: brave-browser-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-videos-api-openapi.yml
- filename: brave-browser-web-api-openapi.yml
  format: yaml
  label: Brave Web API
  slug: brave-browser-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-web-api-openapi.yml
- filename: brave-browser-admin-keys-api-openapi.yml
  format: yaml
  label: Brave Admin Keys API
  slug: brave-browser-admin-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-admin-keys-api-openapi.yml
- filename: brave-browser-api-keys-api-openapi.yml
  format: yaml
  label: Brave Api Keys API
  slug: brave-browser-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-api-keys-api-openapi.yml
- filename: brave-browser-llm-api-openapi.yml
  format: yaml
  label: Brave Llm API
  slug: brave-browser-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-llm-api-openapi.yml
- filename: brave-browser-me-api-openapi.yml
  format: yaml
  label: Brave Me API
  slug: brave-browser-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-me-api-openapi.yml
- filename: brave-browser-usage-api-openapi.yml
  format: yaml
  label: Brave Usage API
  slug: brave-browser-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-usage-api-openapi.yml
- filename: brave-browser-chat-completions-api-openapi.yml
  format: yaml
  label: Brave Chat Completions API
  slug: brave-browser-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-chat-completions-api-openapi.yml
- filename: brave-browser-spell-check-api-openapi.yml
  format: yaml
  label: Brave Spell Check API
  slug: brave-browser-spell-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brave-browser/openapi/brave-browser-spell-check-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuemail ";"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@brave.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: brave.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: brave.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: search.brave.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 01:02:21 2027 GMT
  host: api-dashboard.search.brave.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brave, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Brave
provider_slug: brave-browser
slug: brave-browser-domain-security
source_filename: brave-browser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brave.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: search.brave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\n- host: api-dashboard.search.brave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 01:02:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brave.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuemail \";\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@brave.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brave-browser/security/brave-browser-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Browser
- Search
- Privacy
- Chromium
- Web3
- Artificial Intelligence
- Advertising
---
