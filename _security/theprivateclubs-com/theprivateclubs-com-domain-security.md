---
api_specs:
- filename: theprivateclubs-com-clubs-api-openapi.yml
  format: yaml
  label: Private Clubs Clubs API
  slug: theprivateclubs-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theprivateclubs-com/openapi/theprivateclubs-com-clubs-api-openapi.yml
- filename: theprivateclubs-com-discovery-api-openapi.yml
  format: yaml
  label: Private Clubs Discovery API
  slug: theprivateclubs-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theprivateclubs-com/openapi/theprivateclubs-com-discovery-api-openapi.yml
- filename: theprivateclubs-com-mcp-api-openapi.yml
  format: yaml
  label: Private Clubs MCP API
  slug: theprivateclubs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theprivateclubs-com/openapi/theprivateclubs-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: theprivateclubs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 03:38:19 2027 GMT
  host: theprivateclubs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 17:51:17 2027 GMT
  host: docs.theprivateclubs.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 28 16:13:40 2027 GMT
  host: www.theprivateclubs.com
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
name: Private Clubs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Private Clubs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Private Clubs
provider_slug: theprivateclubs-com
slug: theprivateclubs-com-domain-security
source_filename: theprivateclubs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theprivateclubs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:38:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.theprivateclubs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 17:51:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.theprivateclubs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:13:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: theprivateclubs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theprivateclubs-com/security/theprivateclubs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Private Clubs
- Directory
- Membership
- Clubs
- Lifestyle
---
