---
api_specs:
- filename: launchspy-io-ads-api-openapi.yml
  format: yaml
  label: LaunchSpy Ads API
  slug: launchspy-io-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-ads-api-openapi.yml
- filename: launchspy-io-analysis-api-openapi.yml
  format: yaml
  label: LaunchSpy Analysis API
  slug: launchspy-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-analysis-api-openapi.yml
- filename: launchspy-io-creators-api-openapi.yml
  format: yaml
  label: LaunchSpy Creators API
  slug: launchspy-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-creators-api-openapi.yml
- filename: launchspy-io-funnels-api-openapi.yml
  format: yaml
  label: LaunchSpy Funnels API
  slug: launchspy-io-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-funnels-api-openapi.yml
- filename: launchspy-io-markets-api-openapi.yml
  format: yaml
  label: LaunchSpy Markets API
  slug: launchspy-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-markets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: launchspy.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 13:40:21 2027 GMT
  host: launchspy.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LaunchSpy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LaunchSpy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LaunchSpy
provider_slug: launchspy-io
slug: launchspy-io-domain-security
source_filename: launchspy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: launchspy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:40:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: launchspy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/launchspy-io/security/launchspy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- Marketing
- Creator Economy
- Funnels
- MCP
---
