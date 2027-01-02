---
api_specs:
- filename: cosmicjs-com-blocks-api-openapi.yml
  format: yaml
  label: Cosmic Blocks API
  slug: cosmicjs-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-blocks-api-openapi.yml
- filename: cosmicjs-com-media-api-openapi.yml
  format: yaml
  label: Cosmic Media API
  slug: cosmicjs-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-media-api-openapi.yml
- filename: cosmicjs-com-object-revisions-api-openapi.yml
  format: yaml
  label: Cosmic Object revisions API
  slug: cosmicjs-com-object-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-object-revisions-api-openapi.yml
- filename: cosmicjs-com-object-types-api-openapi.yml
  format: yaml
  label: Cosmic Object types API
  slug: cosmicjs-com-object-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-object-types-api-openapi.yml
- filename: cosmicjs-com-objects-api-openapi.yml
  format: yaml
  label: Cosmic Objects API
  slug: cosmicjs-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-objects-api-openapi.yml
- filename: cosmicjs-com-status-api-openapi.yml
  format: yaml
  label: Cosmic Status API
  slug: cosmicjs-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmicjs-com/openapi/cosmicjs-com-status-api-openapi.yml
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
  domain: cosmicjs.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 19:26:18 2027 GMT
  host: www.cosmicjs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: dapi.cosmicjs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: mcp.cosmicjs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cosmic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosmic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cosmic
provider_slug: cosmicjs-com
slug: cosmicjs-com-domain-security
source_filename: cosmicjs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cosmicjs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:26:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dapi.cosmicjs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\n- host: mcp.cosmicjs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cosmicjs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosmicjs-com/security/cosmicjs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Headless CMS
- Content Management
- Content API
- AI Agents
- MCP
- Webhook
- JAMstack
---
