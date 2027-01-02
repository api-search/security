---
api_specs:
- filename: nindzia-com-account-api-openapi.yml
  format: yaml
  label: PulsePost Account API
  slug: nindzia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-account-api-openapi.yml
- filename: nindzia-com-channels-api-openapi.yml
  format: yaml
  label: PulsePost Channels API
  slug: nindzia-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-channels-api-openapi.yml
- filename: nindzia-com-posts-api-openapi.yml
  format: yaml
  label: PulsePost Posts API
  slug: nindzia-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-posts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nindzia.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 17 04:29:08 2027 GMT
  host: nindzia.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PulsePost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PulsePost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PulsePost
provider_slug: nindzia-com
slug: nindzia-com-domain-security
source_filename: nindzia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nindzia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 04:29:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nindzia.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nindzia-com/security/nindzia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Scheduling
- Publishing
- Content Management
- Marketing
- MCP
- Webhook
---
