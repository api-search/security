---
api_specs:
- filename: yieldmo-canned-reports-api-openapi.yml
  format: yaml
  label: Yieldmo Canned Reports API
  slug: yieldmo-canned-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-canned-reports-api-openapi.yml
- filename: yieldmo-dcs-api-openapi.yml
  format: yaml
  label: Yieldmo Dcs API
  slug: yieldmo-dcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-dcs-api-openapi.yml
- filename: yieldmo-manage-api-openapi.yml
  format: yaml
  label: Yieldmo Manage API
  slug: yieldmo-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-manage-api-openapi.yml
- filename: yieldmo-mcp-api-openapi.yml
  format: yaml
  label: Yieldmo MCP API
  slug: yieldmo-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-mcp-api-openapi.yml
- filename: yieldmo-ping-api-openapi.yml
  format: yaml
  label: Yieldmo Ping API
  slug: yieldmo-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-ping-api-openapi.yml
- filename: yieldmo-register-api-openapi.yml
  format: yaml
  label: Yieldmo Register API
  slug: yieldmo-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-register-api-openapi.yml
- filename: yieldmo-well-known-api-openapi.yml
  format: yaml
  label: Yieldmo .well Known API
  slug: yieldmo-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldmo/openapi/yieldmo-well-known-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yieldmo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prebid.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 13:50:26 2027 GMT
  host: yieldmo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: ads.yieldmo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 21:28:19 2027 GMT
  host: docs.prebid.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yieldmo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yieldmo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yieldmo
provider_slug: yieldmo
slug: yieldmo-domain-security
source_filename: yieldmo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yieldmo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:50:26 2027 GMT\n  hsts: false\n- host: ads.yieldmo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\n- host: docs.prebid.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:28:19 2027 GMT\n  hsts: false\ndomains:\n- domain: yieldmo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: prebid.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yieldmo/security/yieldmo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Programmatic
- Native Advertising
- Ad Exchange
- Publisher Monetization
- Header Bidding
- Contextual Targeting
- Ad Formats
- Supply Side Platform
- Campaign Reporting
- Attention Analytics
- MCP
- Prebid
- AdTech
---
