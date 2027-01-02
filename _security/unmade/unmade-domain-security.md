---
api_specs:
- filename: unmade-design-api-api-openapi.yml
  format: yaml
  label: Unmade Design API
  slug: unmade-design-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmade/openapi/unmade-design-api-api-openapi.yml
- filename: unmade-ecommerce-orders-api-api-openapi.yml
  format: yaml
  label: Unmade Ecommerce Orders API
  slug: unmade-ecommerce-orders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmade/openapi/unmade-ecommerce-orders-api-api-openapi.yml
- filename: unmade-factory-api-api-openapi.yml
  format: yaml
  label: Unmade Factory API
  slug: unmade-factory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmade/openapi/unmade-factory-api-api-openapi.yml
- filename: unmade-outfit-api-api-openapi.yml
  format: yaml
  label: Unmade Outfit API
  slug: unmade-outfit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmade/openapi/unmade-outfit-api-api-openapi.yml
- filename: unmade-transfer-preview-api-api-openapi.yml
  format: yaml
  label: Unmade Transfer Preview API
  slug: unmade-transfer-preview-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmade/openapi/unmade-transfer-preview-api-api-openapi.yml
- filename: unmade-unmade-editor-api-openapi.yml
  format: yaml
  label: Unmade Editor API
  slug: unmade-unmade-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmade/openapi/unmade-unmade-editor-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unmade.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 08:24:26 2027 GMT
  host: unmade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 20:57:48 2027 GMT
  host: engineering.unmade.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: partner-subdomain.embed.unmade.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unmade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unmade, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unmade
provider_slug: unmade
slug: unmade-domain-security
source_filename: unmade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unmade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:24:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: engineering.unmade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:57:48 2027 GMT\n  hsts: false\n- host: partner-subdomain.embed.unmade.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: unmade.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unmade/security/unmade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fashion
- Apparel
- Manufacturing
- Customization
- E-Commerce
- On-Demand Production
- Embedded Commerce
---
