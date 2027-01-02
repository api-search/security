---
api_specs:
- filename: lastminutedealshq-com-check-api-openapi.yml
  format: yaml
  label: lastminutedealshq-com Check API
  slug: lastminutedealshq-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastminutedealshq-com/openapi/lastminutedealshq-com-check-api-openapi.yml
- filename: lastminutedealshq-com-data-api-openapi.yml
  format: yaml
  label: lastminutedealshq-com Data API
  slug: lastminutedealshq-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastminutedealshq-com/openapi/lastminutedealshq-com-data-api-openapi.yml
- filename: lastminutedealshq-com-llms-txt-api-openapi.yml
  format: yaml
  label: lastminutedealshq-com Llms Txt API
  slug: lastminutedealshq-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastminutedealshq-com/openapi/lastminutedealshq-com-llms-txt-api-openapi.yml
- filename: lastminutedealshq-com-monitor-api-openapi.yml
  format: yaml
  label: lastminutedealshq-com Monitor API
  slug: lastminutedealshq-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastminutedealshq-com/openapi/lastminutedealshq-com-monitor-api-openapi.yml
- filename: lastminutedealshq-com-robots-lint-api-openapi.yml
  format: yaml
  label: lastminutedealshq-com Robots Lint API
  slug: lastminutedealshq-com-robots-lint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastminutedealshq-com/openapi/lastminutedealshq-com-robots-lint-api-openapi.yml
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
  domain: lastminutedealshq.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 02:24:58 2027 GMT
  host: lastminutedealshq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 16:52:24 2027 GMT
  host: ai-visibility.lastminutedealshq.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: lastminutedealshq-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lastminutedealshq-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: lastminutedealshq-com
provider_slug: lastminutedealshq-com
slug: lastminutedealshq-com-domain-security
source_filename: lastminutedealshq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lastminutedealshq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 02:24:58 2027 GMT\n  hsts: false\n- host: ai-visibility.lastminutedealshq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 16:52:24 2027 GMT\n  hsts: false\ndomains:\n- domain: lastminutedealshq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lastminutedealshq-com/security/lastminutedealshq-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Marketplace
- Deals
- E-Commerce
---
