---
api_specs:
- filename: searlo-tech-account-api-openapi.yml
  format: yaml
  label: searlo-tech Account API
  slug: searlo-tech-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-account-api-openapi.yml
- filename: searlo-tech-ai-answers-api-openapi.yml
  format: yaml
  label: searlo-tech AI Answers API
  slug: searlo-tech-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-ai-answers-api-openapi.yml
- filename: searlo-tech-async-api-openapi.yml
  format: yaml
  label: searlo-tech Async API
  slug: searlo-tech-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-async-api-openapi.yml
- filename: searlo-tech-domain-api-openapi.yml
  format: yaml
  label: searlo-tech Domain API
  slug: searlo-tech-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-domain-api-openapi.yml
- filename: searlo-tech-rankings-api-openapi.yml
  format: yaml
  label: searlo-tech Rankings API
  slug: searlo-tech-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-rankings-api-openapi.yml
- filename: searlo-tech-search-api-openapi.yml
  format: yaml
  label: searlo-tech Search API
  slug: searlo-tech-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-search-api-openapi.yml
- filename: searlo-tech-serp-api-openapi.yml
  format: yaml
  label: searlo-tech SERP API
  slug: searlo-tech-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-serp-api-openapi.yml
- filename: searlo-tech-tools-api-openapi.yml
  format: yaml
  label: searlo-tech Tools API
  slug: searlo-tech-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-tools-api-openapi.yml
- filename: searlo-tech-web-data-api-openapi.yml
  format: yaml
  label: searlo-tech Web Data API
  slug: searlo-tech-web-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searlo-tech/openapi/searlo-tech-web-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:support@searlo.tech"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: searlo.tech
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:26:03 2027 GMT
  host: searlo.tech
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  2 01:54:52 2027 GMT
  host: api.searlo.tech
  hsts: true
  hsts_max_age: 31536000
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
name: searlo-tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for searlo-tech, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: searlo-tech
provider_slug: searlo-tech
slug: searlo-tech-domain-security
source_filename: searlo-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: searlo.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:26:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.searlo.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:54:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: searlo.tech\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:support@searlo.tech\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searlo-tech/security/searlo-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- SERP
- Artificial Intelligence
- Data
---
