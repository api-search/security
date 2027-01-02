---
api_specs:
- filename: spyfu-account-api-api-openapi.yml
  format: yaml
  label: SpyFu Account API
  slug: spyfu-account-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-account-api-api-openapi.yml
- filename: spyfu-ad-history-research-api-api-openapi.yml
  format: yaml
  label: SpyFu Ad History Research API
  slug: spyfu-ad-history-research-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-ad-history-research-api-api-openapi.yml
- filename: spyfu-competitors-api-api-openapi.yml
  format: yaml
  label: SpyFu Competitors API
  slug: spyfu-competitors-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-competitors-api-api-openapi.yml
- filename: spyfu-domain-stats-api-api-openapi.yml
  format: yaml
  label: SpyFu Domain Stats API
  slug: spyfu-domain-stats-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-domain-stats-api-api-openapi.yml
- filename: spyfu-keyword-research-api-api-openapi.yml
  format: yaml
  label: SpyFu Keyword Research API
  slug: spyfu-keyword-research-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-keyword-research-api-api-openapi.yml
- filename: spyfu-kombat-api-api-openapi.yml
  format: yaml
  label: SpyFu Kombat API
  slug: spyfu-kombat-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-kombat-api-api-openapi.yml
- filename: spyfu-ppc-research-api-api-openapi.yml
  format: yaml
  label: SpyFu PPC Research API
  slug: spyfu-ppc-research-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-ppc-research-api-api-openapi.yml
- filename: spyfu-ranking-history-api-api-openapi.yml
  format: yaml
  label: SpyFu Ranking History API
  slug: spyfu-ranking-history-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-ranking-history-api-api-openapi.yml
- filename: spyfu-seo-research-api-api-openapi.yml
  format: yaml
  label: SpyFu SEO Research API
  slug: spyfu-seo-research-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spyfu/openapi/spyfu-seo-research-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spyfu.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 26 22:02:28 2027 GMT
  host: www.spyfu.com
  hsts: false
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
- cert_expires: Jan 25 21:57:28 2027 GMT
  host: developer.spyfu.com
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
- cert_expires: Feb  2 19:06:13 2027 GMT
  host: api.spyfu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpyFu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpyFu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SpyFu
provider_slug: spyfu
slug: spyfu-domain-security
source_filename: spyfu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spyfu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 22:02:28 2027 GMT\n  hsts: false\n- host: developer.spyfu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:57:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spyfu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:06:13 2027 GMT\n  hsts: null\ndomains:\n- domain: spyfu.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\
  \n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spyfu/security/spyfu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- PPC
- Competitive Intelligence
- Keyword Research
- Ad History
- Backlinks
- Domain Analytics
- SERP
---
