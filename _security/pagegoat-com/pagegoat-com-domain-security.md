---
api_specs:
- filename: pagegoat-com-free-link-claim-controller-api-openapi.yml
  format: yaml
  label: PageGoat Free Link Claim Controller API
  slug: pagegoat-com-free-link-claim-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagegoat-com/openapi/pagegoat-com-free-link-claim-controller-api-openapi.yml
- filename: pagegoat-com-me-controller-api-openapi.yml
  format: yaml
  label: PageGoat Me Controller API
  slug: pagegoat-com-me-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagegoat-com/openapi/pagegoat-com-me-controller-api-openapi.yml
- filename: pagegoat-com-project-controller-api-openapi.yml
  format: yaml
  label: PageGoat Project Controller API
  slug: pagegoat-com-project-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagegoat-com/openapi/pagegoat-com-project-controller-api-openapi.yml
- filename: pagegoat-com-site-controller-api-openapi.yml
  format: yaml
  label: PageGoat Site Controller API
  slug: pagegoat-com-site-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagegoat-com/openapi/pagegoat-com-site-controller-api-openapi.yml
- filename: pagegoat-com-usage-controller-api-openapi.yml
  format: yaml
  label: PageGoat Usage Controller API
  slug: pagegoat-com-usage-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagegoat-com/openapi/pagegoat-com-usage-controller-api-openapi.yml
- filename: pagegoat-com-workspace-controller-api-openapi.yml
  format: yaml
  label: PageGoat Workspace Controller API
  slug: pagegoat-com-workspace-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagegoat-com/openapi/pagegoat-com-workspace-controller-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pagegoat.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 12:05:06 2027 GMT
  host: pagegoat.com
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
- cert_expires: Mar  5 12:05:06 2027 GMT
  host: api.pagegoat.com
  hsts: null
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
name: PageGoat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PageGoat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PageGoat
provider_slug: pagegoat-com
slug: pagegoat-com-domain-security
source_filename: pagegoat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagegoat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:05:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pagegoat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:05:06 2027 GMT\n  hsts: null\ndomains:\n- domain: pagegoat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagegoat-com/security/pagegoat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Sharing
- Link Generation
- Content Hosting
- Developer Tools
- Software-as-a-Service
---
