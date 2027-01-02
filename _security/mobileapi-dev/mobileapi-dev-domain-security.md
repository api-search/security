---
api_specs:
- filename: mobileapi-dev-api-token-auth-api-openapi.yml
  format: yaml
  label: MobileAPI.dev API Token Auth API
  slug: mobileapi-dev-api-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-api-token-auth-api-openapi.yml
- filename: mobileapi-dev-demo-x7k9m2p4-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Demo X7k9m2p4 API
  slug: mobileapi-dev-demo-x7k9m2p4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-demo-x7k9m2p4-api-openapi.yml
- filename: mobileapi-dev-devices-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Devices API
  slug: mobileapi-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-devices-api-openapi.yml
- filename: mobileapi-dev-images-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Images API
  slug: mobileapi-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-images-api-openapi.yml
- filename: mobileapi-dev-manufacturers-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Manufacturers API
  slug: mobileapi-dev-manufacturers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-manufacturers-api-openapi.yml
- filename: mobileapi-dev-me-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Me API
  slug: mobileapi-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-me-api-openapi.yml
- filename: mobileapi-dev-payment-successful-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Payment Successful API
  slug: mobileapi-dev-payment-successful-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-payment-successful-api-openapi.yml
- filename: mobileapi-dev-status-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Status API
  slug: mobileapi-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-status-api-openapi.yml
- filename: mobileapi-dev-firewall-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Firewall API
  slug: mobileapi-dev-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-firewall-api-openapi.yml
- filename: mobileapi-dev-demo-sz2zkovbxftxfaruqovjvt5wtez7vd-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Demo Sz2 ZK Ov Bxf TXF Ar UQOV Jvt5 W Te Z7Vd API
  slug: mobileapi-dev-demo-sz2zkovbxftxfaruqovjvt5wtez7vd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-demo-sz2zkovbxftxfaruqovjvt5wtez7vd-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: mobileapi.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:50:39 2027 GMT
  host: www.mobileapi.dev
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
- cert_expires: Mar  1 23:50:39 2027 GMT
  host: mobileapi.dev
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
- cert_expires: Mar  1 23:50:39 2027 GMT
  host: api.mobileapi.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MobileAPI.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MobileAPI.dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MobileAPI.dev
provider_slug: mobileapi-dev
slug: mobileapi-dev-domain-security
source_filename: mobileapi-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mobileapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mobileapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mobileapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mobileapi.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobileapi-dev/security/mobileapi-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data API
- Developer Tools
- Device Specifications
- Mobile Data
- Phone Specs
- REST API
- Software-as-a-Service
---
