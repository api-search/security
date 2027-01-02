---
api_specs:
- filename: swifai-openapi-generated.yml
  format: yaml
  label: Swif.ai Public API
  slug: swif-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swifai/openapi/_ae-authored/swifai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "zerossl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swif.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jun 30 19:00:18 2027 GMT
  host: www.swif.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swif.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swif.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Swif.ai
provider_slug: swifai
slug: swifai-domain-security
source_filename: swifai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swif.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 19:00:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swif.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"zerossl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swifai/security/swifai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Device Management
- Mobile Device Management
- Unified Endpoint Management
- Compliance
- Security
- MCP
- Identity and Access Management
---
