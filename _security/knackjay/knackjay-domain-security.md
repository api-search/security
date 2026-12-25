---
api_specs:
- filename: knackjay-accounts-api-openapi.yml
  format: yaml
  label: Knackjay Accounts API
  slug: knackjay-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-accounts-api-openapi.yml
- filename: knackjay-discovery-api-openapi.yml
  format: yaml
  label: Knackjay Discovery API
  slug: knackjay-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-discovery-api-openapi.yml
- filename: knackjay-oauth-api-openapi.yml
  format: yaml
  label: Knackjay OAuth API
  slug: knackjay-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-oauth-api-openapi.yml
- filename: knackjay-posts-api-openapi.yml
  format: yaml
  label: Knackjay Posts API
  slug: knackjay-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-posts-api-openapi.yml
- filename: knackjay-webhooks-api-openapi.yml
  format: yaml
  label: Knackjay Webhooks API
  slug: knackjay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: knackjay.com
  mta_sts: false
  mx: 2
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
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yawplet.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 31 00:57:55 2027 GMT
  host: knackjay.com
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
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: yawplet.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Knackjay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Knackjay, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Knackjay
provider_slug: knackjay
slug: knackjay-domain-security
source_filename: knackjay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: knackjay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 00:57:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: yawplet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: knackjay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n- domain: yawplet.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knackjay/security/knackjay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Skills
- Prompts
- Community
- Platform
- AI Agents
- Agent Skills
- Model Context Protocol
---
