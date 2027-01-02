---
api_specs:
- filename: watchguard-accounts-api-openapi.yml
  format: yaml
  label: WatchGuard Accounts API
  slug: watchguard-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-accounts-api-openapi.yml
- filename: watchguard-activations-api-openapi.yml
  format: yaml
  label: WatchGuard Activations API
  slug: watchguard-activations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-activations-api-openapi.yml
- filename: watchguard-allocations-api-openapi.yml
  format: yaml
  label: WatchGuard Allocations API
  slug: watchguard-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-allocations-api-openapi.yml
- filename: watchguard-authorization-api-openapi.yml
  format: yaml
  label: WatchGuard Authorization API
  slug: watchguard-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-authorization-api-openapi.yml
- filename: watchguard-configurations-api-openapi.yml
  format: yaml
  label: WatchGuard Configurations API
  slug: watchguard-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-configurations-api-openapi.yml
- filename: watchguard-device-actions-api-openapi.yml
  format: yaml
  label: WatchGuard Device Actions API
  slug: watchguard-device-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-device-actions-api-openapi.yml
- filename: watchguard-devices-api-openapi.yml
  format: yaml
  label: WatchGuard Devices API
  slug: watchguard-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-devices-api-openapi.yml
- filename: watchguard-licenses-api-openapi.yml
  format: yaml
  label: WatchGuard Licenses API
  slug: watchguard-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-licenses-api-openapi.yml
- filename: watchguard-operators-api-openapi.yml
  format: yaml
  label: WatchGuard Operators API
  slug: watchguard-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-operators-api-openapi.yml
- filename: watchguard-risk-assessment-api-openapi.yml
  format: yaml
  label: WatchGuard Risk Assessment API
  slug: watchguard-risk-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-risk-assessment-api-openapi.yml
- filename: watchguard-security-events-api-openapi.yml
  format: yaml
  label: WatchGuard Security Events API
  slug: watchguard-security-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchguard/openapi/watchguard-security-events-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "cloudflare.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:itoperations@watchguard.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: watchguard.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Jun 18 23:59:59 2027 GMT
  host: www.watchguard.com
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
- cert_expires: Jun 24 07:40:03 2027 GMT
  host: api.usa.cloud.watchguard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.eu.cloud.watchguard.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WatchGuard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WatchGuard, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WatchGuard
provider_slug: watchguard
slug: watchguard-domain-security
source_filename: watchguard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.watchguard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usa.cloud.watchguard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 07:40:03 2027 GMT\n  hsts: null\n- host: api.eu.cloud.watchguard.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: watchguard.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:itoperations@watchguard.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/watchguard/security/watchguard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- Endpoint Security
- Firewall
- MFA
- Network Security
- Zero Trust
---
