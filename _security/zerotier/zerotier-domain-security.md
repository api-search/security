---
api_specs:
- filename: zerotier-controller-api-openapi.yml
  format: yaml
  label: ZeroTier Controller API
  slug: zerotier-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-controller-api-openapi.yml
- filename: zerotier-network-api-openapi.yml
  format: yaml
  label: ZeroTier Network API
  slug: zerotier-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-network-api-openapi.yml
- filename: zerotier-network-member-api-openapi.yml
  format: yaml
  label: ZeroTier Network Member API
  slug: zerotier-network-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-network-member-api-openapi.yml
- filename: zerotier-organizations-api-openapi.yml
  format: yaml
  label: ZeroTier Organizations API
  slug: zerotier-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-organizations-api-openapi.yml
- filename: zerotier-peer-api-openapi.yml
  format: yaml
  label: ZeroTier Peer API
  slug: zerotier-peer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-peer-api-openapi.yml
- filename: zerotier-status-api-openapi.yml
  format: yaml
  label: ZeroTier Status API
  slug: zerotier-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-status-api-openapi.yml
- filename: zerotier-user-api-openapi.yml
  format: yaml
  label: ZeroTier User API
  slug: zerotier-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-user-api-openapi.yml
- filename: zerotier-util-api-openapi.yml
  format: yaml
  label: ZeroTier Util API
  slug: zerotier-util-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotier/openapi/zerotier-util-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: zerotier.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Jan 17 13:55:15 2027 GMT
  host: www.zerotier.com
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
- cert_expires: Mar  4 01:09:58 2027 GMT
  host: docs.zerotier.com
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
- cert_expires: Mar  3 01:11:30 2027 GMT
  host: api.zerotier.com
  hsts: null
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
name: ZeroTier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroTier, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ZeroTier
provider_slug: zerotier
slug: zerotier-domain-security
source_filename: zerotier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zerotier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:55:15 2027 GMT\n  hsts: false\n- host: docs.zerotier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:09:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zerotier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:11:30 2027 GMT\n  hsts: null\ndomains:\n- domain: zerotier.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerotier/security/zerotier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Networking
- Software Defined Networking
- SDN
- VPN
- Security
- Connectivity
- Overlay Network
- Zero Trust
- Infrastructure
---
