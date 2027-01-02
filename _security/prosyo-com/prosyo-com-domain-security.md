---
api_specs:
- filename: prosyo-com-content-api-openapi.yml
  format: yaml
  label: Prosyo Content API
  slug: prosyo-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-content-api-openapi.yml
- filename: prosyo-com-health-api-openapi.yml
  format: yaml
  label: Prosyo Health API
  slug: prosyo-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-health-api-openapi.yml
- filename: prosyo-com-overview-api-openapi.yml
  format: yaml
  label: Prosyo Overview API
  slug: prosyo-com-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-overview-api-openapi.yml
- filename: prosyo-com-page-api-openapi.yml
  format: yaml
  label: Prosyo Page API
  slug: prosyo-com-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-page-api-openapi.yml
- filename: prosyo-com-search-api-openapi.yml
  format: yaml
  label: Prosyo Search API
  slug: prosyo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: prosyo.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: prosyo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 17:24:40 2027 GMT
  host: prosyo.com
  hsts: false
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
name: Prosyo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prosyo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prosyo
provider_slug: prosyo-com
slug: prosyo-com-domain-security
source_filename: prosyo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prosyo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:24:40 2027 GMT\n  hsts: false\ndomains:\n- domain: prosyo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: prosyo.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/prosyo-com/security/prosyo-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Outreach
- Sales
- Marketing
---
