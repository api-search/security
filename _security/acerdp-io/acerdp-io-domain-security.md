---
api_specs:
- filename: acerdp-io-account-api-openapi.yml
  format: yaml
  label: AceRDP Account API
  slug: acerdp-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-account-api-openapi.yml
- filename: acerdp-io-add-ons-api-openapi.yml
  format: yaml
  label: AceRDP Add Ons API
  slug: acerdp-io-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-add-ons-api-openapi.yml
- filename: acerdp-io-billing-api-openapi.yml
  format: yaml
  label: AceRDP Billing API
  slug: acerdp-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-billing-api-openapi.yml
- filename: acerdp-io-catalog-api-openapi.yml
  format: yaml
  label: AceRDP Catalog API
  slug: acerdp-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-catalog-api-openapi.yml
- filename: acerdp-io-diagnostics-api-openapi.yml
  format: yaml
  label: AceRDP Diagnostics API
  slug: acerdp-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-diagnostics-api-openapi.yml
- filename: acerdp-io-events-api-openapi.yml
  format: yaml
  label: AceRDP Events API
  slug: acerdp-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-events-api-openapi.yml
- filename: acerdp-io-extra-ip-addresses-api-openapi.yml
  format: yaml
  label: AceRDP Extra IP addresses API
  slug: acerdp-io-extra-ip-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-extra-ip-addresses-api-openapi.yml
- filename: acerdp-io-location-api-openapi.yml
  format: yaml
  label: AceRDP Location API
  slug: acerdp-io-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-location-api-openapi.yml
- filename: acerdp-io-monitoring-api-openapi.yml
  format: yaml
  label: AceRDP Monitoring API
  slug: acerdp-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-monitoring-api-openapi.yml
- filename: acerdp-io-new-ip-address-api-openapi.yml
  format: yaml
  label: AceRDP New IP address API
  slug: acerdp-io-new-ip-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-new-ip-address-api-openapi.yml
- filename: acerdp-io-notifications-api-openapi.yml
  format: yaml
  label: AceRDP Notifications API
  slug: acerdp-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-notifications-api-openapi.yml
- filename: acerdp-io-power-api-openapi.yml
  format: yaml
  label: AceRDP Power API
  slug: acerdp-io-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-power-api-openapi.yml
- filename: acerdp-io-recovery-api-openapi.yml
  format: yaml
  label: AceRDP Recovery API
  slug: acerdp-io-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-recovery-api-openapi.yml
- filename: acerdp-io-security-api-openapi.yml
  format: yaml
  label: AceRDP Security API
  slug: acerdp-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-security-api-openapi.yml
- filename: acerdp-io-servers-api-openapi.yml
  format: yaml
  label: AceRDP Servers API
  slug: acerdp-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-servers-api-openapi.yml
- filename: acerdp-io-ssh-keys-api-openapi.yml
  format: yaml
  label: AceRDP SSH keys API
  slug: acerdp-io-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-ssh-keys-api-openapi.yml
- filename: acerdp-io-support-api-openapi.yml
  format: yaml
  label: AceRDP Support API
  slug: acerdp-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-support-api-openapi.yml
- filename: acerdp-io-webhooks-api-openapi.yml
  format: yaml
  label: AceRDP Webhooks API
  slug: acerdp-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: acerdp.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 01:33:10 2027 GMT
  host: acerdp.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AceRDP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AceRDP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AceRDP
provider_slug: acerdp-io
slug: acerdp-io-domain-security
source_filename: acerdp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acerdp.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 01:33:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: acerdp.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acerdp-io/security/acerdp-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cloud Hosting
- VPS
- Windows RDP
- Virtual Machines
- Infrastructure
- MCP
- Webhook
---
