---
api_specs:
- filename: layerv-openapi-generated.yml
  format: yaml
  label: qURL (LayerV) API
  slug: layerv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layerv/openapi/_ae-authored/layerv-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "starfieldtech.com"
  - 0 iodef "mailto:security@layerv.ai"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: layerv.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jul  1 20:23:25 2027 GMT
  host: layerv.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 18:34:03 2027 GMT
  host: api.layerv.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: qURL (LayerV) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for qURL (LayerV), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: qURL (LayerV)
provider_slug: layerv
slug: layerv-domain-security
source_filename: layerv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layerv.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 20:23:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.layerv.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 18:34:03 2027 GMT\n  hsts: null\ndomains:\n- domain: layerv.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"starfieldtech.com\"\n  - 0 iodef \"mailto:security@layerv.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layerv/security/layerv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Private Access
- Zero-Exposure
- Enterprise
---
