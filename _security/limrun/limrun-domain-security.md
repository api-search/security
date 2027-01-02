---
api_specs:
- filename: limrun-analytics-api-openapi.yml
  format: yaml
  label: Limrun Analytics API
  slug: limrun-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-analytics-api-openapi.yml
- filename: limrun-android-instances-api-openapi.yml
  format: yaml
  label: Limrun Android Instances API
  slug: limrun-android-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-android-instances-api-openapi.yml
- filename: limrun-assets-api-openapi.yml
  format: yaml
  label: Limrun Assets API
  slug: limrun-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-assets-api-openapi.yml
- filename: limrun-downloads-api-openapi.yml
  format: yaml
  label: Limrun Downloads API
  slug: limrun-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-downloads-api-openapi.yml
- filename: limrun-gradle-instances-api-openapi.yml
  format: yaml
  label: Limrun Gradle Instances API
  slug: limrun-gradle-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-gradle-instances-api-openapi.yml
- filename: limrun-ios-instances-api-openapi.yml
  format: yaml
  label: Limrun Ios Instances API
  slug: limrun-ios-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-ios-instances-api-openapi.yml
- filename: limrun-xcode-instances-api-openapi.yml
  format: yaml
  label: Limrun Xcode Instances API
  slug: limrun-xcode-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limrun/openapi/limrun-xcode-instances-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lim.run
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: limrun.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Mar  5 18:31:45 2027 GMT
  host: lim.run
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 11 18:21:32 2027 GMT
  host: docs.limrun.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:21:32 2027 GMT
  host: api.limrun.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Limrun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Limrun, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Limrun
provider_slug: limrun
slug: limrun-domain-security
source_filename: limrun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lim.run\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:31:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.limrun.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:21:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.limrun.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:21:32 2027 GMT\n  hsts: null\ndomains:\n- domain: lim.run\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: limrun.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/limrun/security/limrun-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Mobile
- iOS
- Android
- Simulator
- Emulators
- Cloud Infrastructure
- Continuous Integration
- Developer Tools
- Testing
- Agents
- MCP
- Sandbox
- Xcode
---
