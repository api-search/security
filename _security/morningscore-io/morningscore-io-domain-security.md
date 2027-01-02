---
api_specs:
- filename: morningscore-io-ai-api-openapi.yml
  format: yaml
  label: Morningscore AI API
  slug: morningscore-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-ai-api-openapi.yml
- filename: morningscore-io-competitors-api-openapi.yml
  format: yaml
  label: Morningscore Competitors API
  slug: morningscore-io-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-competitors-api-openapi.yml
- filename: morningscore-io-domains-api-openapi.yml
  format: yaml
  label: Morningscore Domains API
  slug: morningscore-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-domains-api-openapi.yml
- filename: morningscore-io-geohealth-api-openapi.yml
  format: yaml
  label: Morningscore Geo Health API
  slug: morningscore-io-geohealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-geohealth-api-openapi.yml
- filename: morningscore-io-health-api-openapi.yml
  format: yaml
  label: Morningscore Health API
  slug: morningscore-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-health-api-openapi.yml
- filename: morningscore-io-keywords-api-openapi.yml
  format: yaml
  label: Morningscore Keywords API
  slug: morningscore-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-keywords-api-openapi.yml
- filename: morningscore-io-links-api-openapi.yml
  format: yaml
  label: Morningscore Links API
  slug: morningscore-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-links-api-openapi.yml
- filename: morningscore-io-missions-api-openapi.yml
  format: yaml
  label: Morningscore Missions API
  slug: morningscore-io-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-missions-api-openapi.yml
- filename: morningscore-io-mschat-api-openapi.yml
  format: yaml
  label: Morningscore Ms Chat API
  slug: morningscore-io-mschat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-mschat-api-openapi.yml
- filename: morningscore-io-other-api-openapi.yml
  format: yaml
  label: Morningscore Other API
  slug: morningscore-io-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-other-api-openapi.yml
- filename: morningscore-io-pagebooster-api-openapi.yml
  format: yaml
  label: Morningscore Page Booster API
  slug: morningscore-io-pagebooster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-pagebooster-api-openapi.yml
- filename: morningscore-io-reports-api-openapi.yml
  format: yaml
  label: Morningscore Reports API
  slug: morningscore-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-reports-api-openapi.yml
- filename: morningscore-io-searchconsole-api-openapi.yml
  format: yaml
  label: Morningscore Search Console API
  slug: morningscore-io-searchconsole-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-searchconsole-api-openapi.yml
- filename: morningscore-io-writer-api-openapi.yml
  format: yaml
  label: Morningscore Writer API
  slug: morningscore-io-writer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-writer-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: morningscore.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 28 11:29:43 2027 GMT
  host: morningscore.io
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
- cert_expires: Feb  7 11:56:15 2027 GMT
  host: help.morningscore.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 00:24:15 2027 GMT
  host: api.morningscore.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Morningscore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morningscore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Morningscore
provider_slug: morningscore-io
slug: morningscore-io-domain-security
source_filename: morningscore-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: morningscore.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 11:29:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.morningscore.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:56:15 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.morningscore.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:24:15 2027 GMT\n  hsts: false\ndomains:\n- domain: morningscore.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 6\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morningscore-io/security/morningscore-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- SEO
- Marketing
- Growth
- Artificial Intelligence
- Denmark
---
