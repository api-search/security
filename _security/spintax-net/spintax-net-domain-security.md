---
api_specs:
- filename: spintax-net-accounts-api-openapi.yml
  format: yaml
  label: spintax-net Accounts API
  slug: spintax-net-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-accounts-api-openapi.yml
- filename: spintax-net-billing-api-openapi.yml
  format: yaml
  label: spintax-net Billing API
  slug: spintax-net-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-billing-api-openapi.yml
- filename: spintax-net-keys-api-openapi.yml
  format: yaml
  label: spintax-net Keys API
  slug: spintax-net-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-keys-api-openapi.yml
- filename: spintax-net-link-hosts-api-openapi.yml
  format: yaml
  label: spintax-net Link Hosts API
  slug: spintax-net-link-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-link-hosts-api-openapi.yml
- filename: spintax-net-links-api-openapi.yml
  format: yaml
  label: spintax-net Links API
  slug: spintax-net-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-links-api-openapi.yml
- filename: spintax-net-me-api-openapi.yml
  format: yaml
  label: spintax-net Me API
  slug: spintax-net-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-me-api-openapi.yml
- filename: spintax-net-partner-api-openapi.yml
  format: yaml
  label: spintax-net Partner API
  slug: spintax-net-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-partner-api-openapi.yml
- filename: spintax-net-sites-api-openapi.yml
  format: yaml
  label: spintax-net Sites API
  slug: spintax-net-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spintax-net/openapi/spintax-net-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: spintax.net
    published: true
  dnssec: true
  dnssec_validated: true
  domain: spintax.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clx.cx
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 00:56:32 2027 GMT
  host: spintax.net
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 10 10:27:43 2027 GMT
  host: clx.cx
  hsts: false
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
name: spintax-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spintax-net, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: spintax-net
provider_slug: spintax-net
slug: spintax-net-domain-security
source_filename: spintax-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spintax.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:56:32 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: clx.cx\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:27:43 2027 GMT\n  hsts: false\ndomains:\n- domain: spintax.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: spintax.net\n      alpn:\n      - h2\n    agents: []\n- domain:\
  \ clx.cx\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spintax-net/security/spintax-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Spintax
- Content Generation
- Template Engine
- Open Source
---
