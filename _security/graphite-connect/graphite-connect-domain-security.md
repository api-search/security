---
api_specs:
- filename: graphite-connect-oauth-api-openapi.yml
  format: yaml
  label: Graphite Connect OAuth API
  slug: graphite-connect-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-connect/openapi/graphite-connect-oauth-api-openapi.yml
- filename: graphite-connect-profile-api-openapi.yml
  format: yaml
  label: Graphite Connect Profile API
  slug: graphite-connect-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-connect/openapi/graphite-connect-profile-api-openapi.yml
- filename: graphite-connect-search-api-openapi.yml
  format: yaml
  label: Graphite Connect Search API
  slug: graphite-connect-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-connect/openapi/graphite-connect-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: graphiteconnect.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: projectgraphite.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 20:02:19 2027 GMT
  host: www.graphiteconnect.com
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
- cert_expires: Feb 21 22:00:52 2027 GMT
  host: poc.projectgraphite.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Graphite Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Graphite Connect, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Graphite Connect
provider_slug: graphite-connect
slug: graphite-connect-domain-security
source_filename: graphite-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.graphiteconnect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:02:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: poc.projectgraphite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:00:52 2027 GMT\n  hsts: false\ndomains:\n- domain: graphiteconnect.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ projectgraphite.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/graphite-connect/security/graphite-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Supplier Management
- Procurement
- Artificial Intelligence
- Risk Management
---
