---
api_specs:
- filename: navistone-api-info-api-openapi.yml
  format: yaml
  label: NaviStone API Info API
  slug: navistone-api-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-api-info-api-openapi.yml
- filename: navistone-campaigns-api-openapi.yml
  format: yaml
  label: NaviStone Campaigns API
  slug: navistone-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-campaigns-api-openapi.yml
- filename: navistone-clients-api-openapi.yml
  format: yaml
  label: NaviStone Clients API
  slug: navistone-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-clients-api-openapi.yml
- filename: navistone-domains-api-openapi.yml
  format: yaml
  label: NaviStone Domains API
  slug: navistone-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-domains-api-openapi.yml
- filename: navistone-geo-targeting-api-openapi.yml
  format: yaml
  label: NaviStone Geo Targeting API
  slug: navistone-geo-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-geo-targeting-api-openapi.yml
- filename: navistone-health-api-openapi.yml
  format: yaml
  label: NaviStone Health API
  slug: navistone-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-health-api-openapi.yml
- filename: navistone-output-api-openapi.yml
  format: yaml
  label: NaviStone Output API
  slug: navistone-output-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-output-api-openapi.yml
- filename: navistone-segments-api-openapi.yml
  format: yaml
  label: NaviStone Segments API
  slug: navistone-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navistone/openapi/navistone-segments-api-openapi.yml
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
  domain: navistone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - microsoft
hosts:
- cert_expires: Feb 13 22:28:05 2027 GMT
  host: www.navistone.com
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
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: docs.navistone.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NaviStone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NaviStone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NaviStone
provider_slug: navistone
slug: navistone-domain-security
source_filename: navistone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.navistone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:28:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.navistone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: false\ndomains:\n- domain: navistone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navistone/security/navistone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Direct Mail
- Advertising
- Customer Acquisition
- Audience Targeting
- MarTech
- AdTech
- Postcards
- Retargeting
---
