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
- caa:
  - 0 iodef "mailto:security@layerv.ai"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: layerv.ai
  spf: true
hosts:
- cert_expires: May 18 23:59:59 2027 GMT
  host: layerv.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: qURL (LayerV) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for qURL (LayerV), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: qURL (LayerV)
provider_slug: layerv
slug: layerv-domain-security
source_filename: layerv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layerv.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: layerv.ai\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:security@layerv.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layerv/security/layerv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Private Access
- Zero-Exposure
- Enterprise
---
