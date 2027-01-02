---
api_specs:
- filename: comos-gateway-com-actions-api-openapi.yml
  format: yaml
  label: comos-gateway-com Actions API
  slug: comos-gateway-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comos-gateway-com/openapi/comos-gateway-com-actions-api-openapi.yml
- filename: comos-gateway-com-tools-api-openapi.yml
  format: yaml
  label: comos-gateway-com Tools API
  slug: comos-gateway-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comos-gateway-com/openapi/comos-gateway-com-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: comos-gateway.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: comos-federation.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 13:08:34 2027 GMT
  host: comos-gateway.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 12:05:54 2027 GMT
  host: mcp.comos-federation.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: comos-gateway-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for comos-gateway-com, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: comos-gateway-com
provider_slug: comos-gateway-com
slug: comos-gateway-com-domain-security
source_filename: comos-gateway-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: comos-gateway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:08:34 2027 GMT\n  hsts: false\n- host: mcp.comos-federation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:05:54 2027 GMT\n  hsts: false\ndomains:\n- domain: comos-gateway.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: comos-federation.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/comos-gateway-com/security/comos-gateway-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Federation
- On-Premises
- Commerce
---
