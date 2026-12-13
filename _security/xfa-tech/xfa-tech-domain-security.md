---
api_specs:
- filename: xfa-tech-affiliations-api-openapi.yml
  format: yaml
  label: xfa-tech Affiliations API
  slug: xfa-tech-affiliations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-affiliations-api-openapi.yml
- filename: xfa-tech-applications-api-openapi.yml
  format: yaml
  label: xfa-tech Applications API
  slug: xfa-tech-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-applications-api-openapi.yml
- filename: xfa-tech-breach-monitoring-api-openapi.yml
  format: yaml
  label: xfa-tech Breach Monitoring API
  slug: xfa-tech-breach-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-breach-monitoring-api-openapi.yml
- filename: xfa-tech-connect-api-openapi.yml
  format: yaml
  label: xfa-tech Connect API
  slug: xfa-tech-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-connect-api-openapi.yml
- filename: xfa-tech-demo-api-openapi.yml
  format: yaml
  label: xfa-tech Demo API
  slug: xfa-tech-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-demo-api-openapi.yml
- filename: xfa-tech-devices-api-openapi.yml
  format: yaml
  label: xfa-tech Devices API
  slug: xfa-tech-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-devices-api-openapi.yml
- filename: xfa-tech-discountcodes-api-openapi.yml
  format: yaml
  label: xfa-tech Discount Codes API
  slug: xfa-tech-discountcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-discountcodes-api-openapi.yml
- filename: xfa-tech-invitations-api-openapi.yml
  format: yaml
  label: xfa-tech Invitations API
  slug: xfa-tech-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-invitations-api-openapi.yml
- filename: xfa-tech-messaging-api-openapi.yml
  format: yaml
  label: xfa-tech Messaging API
  slug: xfa-tech-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-messaging-api-openapi.yml
- filename: xfa-tech-organizations-api-openapi.yml
  format: yaml
  label: xfa-tech Organizations API
  slug: xfa-tech-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-organizations-api-openapi.yml
- filename: xfa-tech-phishing-configs-api-openapi.yml
  format: yaml
  label: xfa-tech Phishing Configs API
  slug: xfa-tech-phishing-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-phishing-configs-api-openapi.yml
- filename: xfa-tech-referral-api-openapi.yml
  format: yaml
  label: xfa-tech Referral API
  slug: xfa-tech-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-referral-api-openapi.yml
- filename: xfa-tech-roles-api-openapi.yml
  format: yaml
  label: xfa-tech Roles API
  slug: xfa-tech-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-roles-api-openapi.yml
- filename: xfa-tech-shared-signals-api-openapi.yml
  format: yaml
  label: xfa-tech Shared Signals API
  slug: xfa-tech-shared-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-shared-signals-api-openapi.yml
- filename: xfa-tech-snapshots-api-openapi.yml
  format: yaml
  label: xfa-tech Snapshots API
  slug: xfa-tech-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-snapshots-api-openapi.yml
- filename: xfa-tech-transactions-api-openapi.yml
  format: yaml
  label: xfa-tech Transactions API
  slug: xfa-tech-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-transactions-api-openapi.yml
- filename: xfa-tech-usersdetails-api-openapi.yml
  format: yaml
  label: xfa-tech Users Details API
  slug: xfa-tech-usersdetails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-usersdetails-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: xfa.tech
  spf: true
hosts:
- cert_expires: Jan 22 16:47:37 2027 GMT
  host: xfa.tech
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: xfa-tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xfa-tech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: xfa-tech
provider_slug: xfa-tech
slug: xfa-tech-domain-security
source_filename: xfa-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xfa.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:47:37 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: xfa.tech\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xfa-tech/security/xfa-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Device Security
- Identity Verification
- BYOD
- MFA
---
