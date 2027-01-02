---
api_specs:
- filename: butterflymx-access-groups-api-openapi.yml
  format: yaml
  label: ButterflyMX Access groups API
  slug: butterflymx-access-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-access-groups-api-openapi.yml
- filename: butterflymx-access-logs-api-openapi.yml
  format: yaml
  label: ButterflyMX Access Logs API
  slug: butterflymx-access-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-access-logs-api-openapi.yml
- filename: butterflymx-access-points-api-openapi.yml
  format: yaml
  label: ButterflyMX Access Points API
  slug: butterflymx-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-access-points-api-openapi.yml
- filename: butterflymx-access-tools-api-openapi.yml
  format: yaml
  label: ButterflyMX Access Tools API
  slug: butterflymx-access-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-access-tools-api-openapi.yml
- filename: butterflymx-building-integrations-api-openapi.yml
  format: yaml
  label: ButterflyMX Building Integrations API
  slug: butterflymx-building-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-building-integrations-api-openapi.yml
- filename: butterflymx-buildings-api-openapi.yml
  format: yaml
  label: ButterflyMX Buildings API
  slug: butterflymx-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-buildings-api-openapi.yml
- filename: butterflymx-calls-api-openapi.yml
  format: yaml
  label: ButterflyMX Calls API
  slug: butterflymx-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-calls-api-openapi.yml
- filename: butterflymx-devices-api-openapi.yml
  format: yaml
  label: ButterflyMX Devices API
  slug: butterflymx-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-devices-api-openapi.yml
- filename: butterflymx-door-release-requests-api-openapi.yml
  format: yaml
  label: ButterflyMX Door Release Requests API
  slug: butterflymx-door-release-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-door-release-requests-api-openapi.yml
- filename: butterflymx-keychains-api-openapi.yml
  format: yaml
  label: ButterflyMX Keychains API
  slug: butterflymx-keychains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-keychains-api-openapi.yml
- filename: butterflymx-tenant-integrations-api-openapi.yml
  format: yaml
  label: ButterflyMX Tenant Integrations API
  slug: butterflymx-tenant-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-tenant-integrations-api-openapi.yml
- filename: butterflymx-tenants-api-openapi.yml
  format: yaml
  label: ButterflyMX Tenants API
  slug: butterflymx-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-tenants-api-openapi.yml
- filename: butterflymx-units-api-openapi.yml
  format: yaml
  label: ButterflyMX Units API
  slug: butterflymx-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-units-api-openapi.yml
- filename: butterflymx-virtual-keys-api-openapi.yml
  format: yaml
  label: ButterflyMX Virtual Keys API
  slug: butterflymx-virtual-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butterflymx/openapi/butterflymx-virtual-keys-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: butterflymx.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: butterflymx.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:06:38 2027 GMT
  host: apidocs.butterflymx.com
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
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.butterflymx.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ButterflyMX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ButterflyMX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ButterflyMX
provider_slug: butterflymx
slug: butterflymx-domain-security
source_filename: butterflymx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: butterflymx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: apidocs.butterflymx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:06:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.butterflymx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: butterflymx.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/butterflymx/security/butterflymx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Access Control
- Physical Access
- Smart Intercom
- PropTech
- Property Management
- Multifamily
- Building Automation
- Visitor Management
- IoT
- Smart Locks
- OAuth
- Webhook
- Authentication
---
