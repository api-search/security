---
api_specs:
- filename: code-ocean-capsules-api-openapi.yml
  format: yaml
  label: Code Ocean Capsules API
  slug: code-ocean-capsules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/code-ocean/openapi/code-ocean-capsules-api-openapi.yml
- filename: code-ocean-computations-api-openapi.yml
  format: yaml
  label: Code Ocean Computations API
  slug: code-ocean-computations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/code-ocean/openapi/code-ocean-computations-api-openapi.yml
- filename: code-ocean-data-assets-api-openapi.yml
  format: yaml
  label: Code Ocean Data Assets API
  slug: code-ocean-data-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/code-ocean/openapi/code-ocean-data-assets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue ";"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codeocean.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
hosts:
- cert_expires: May 22 13:16:37 2027 GMT
  host: www.codeocean.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 17:23:13 2027 GMT
  host: docs.codeocean.com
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
- cert_expires: May 22 13:16:37 2027 GMT
  host: codeocean.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Code Ocean Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Code Ocean, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Code Ocean
provider_slug: code-ocean
slug: code-ocean-domain-security
source_filename: code-ocean-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.codeocean.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 13:16:37 2027 GMT\n  hsts: null\n- host: docs.codeocean.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: codeocean.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 13:16:37 2027 GMT\n  hsts: null\ndomains:\n- domain: codeocean.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/code-ocean/security/code-ocean-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Reproducible Research
- Computational Science
- Data Science
- Research Computing
- Life Sciences
- Pipelines
- MLOps
- Cloud Platform
- Developer Tools
---
