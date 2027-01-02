---
api_specs:
- filename: messente-account-balance-api-openapi.yml
  format: yaml
  label: Messente Account Balance API
  slug: messente-account-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-account-balance-api-openapi.yml
- filename: messente-blacklist-api-openapi.yml
  format: yaml
  label: Messente Blacklist API
  slug: messente-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-blacklist-api-openapi.yml
- filename: messente-bulk-messaging-api-openapi.yml
  format: yaml
  label: Messente Bulk Messaging API
  slug: messente-bulk-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-bulk-messaging-api-openapi.yml
- filename: messente-contacts-api-openapi.yml
  format: yaml
  label: Messente Contacts API
  slug: messente-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-contacts-api-openapi.yml
- filename: messente-delivery-report-api-openapi.yml
  format: yaml
  label: Messente Delivery Report API
  slug: messente-delivery-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-delivery-report-api-openapi.yml
- filename: messente-groups-api-openapi.yml
  format: yaml
  label: Messente Groups API
  slug: messente-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-groups-api-openapi.yml
- filename: messente-number-lookup-api-openapi.yml
  format: yaml
  label: Messente Number Lookup API
  slug: messente-number-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-number-lookup-api-openapi.yml
- filename: messente-number-verification-api-openapi.yml
  format: yaml
  label: Messente Number Verification API
  slug: messente-number-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-number-verification-api-openapi.yml
- filename: messente-omnimessage-api-openapi.yml
  format: yaml
  label: Messente Omnimessage API
  slug: messente-omnimessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-omnimessage-api-openapi.yml
- filename: messente-pricing-api-openapi.yml
  format: yaml
  label: Messente Pricing API
  slug: messente-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-pricing-api-openapi.yml
- filename: messente-statistics-api-openapi.yml
  format: yaml
  label: Messente Statistics API
  slug: messente-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messente/openapi/messente-statistics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: messente.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 17:06:16 2027 GMT
  host: messente.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:08:29 2027 GMT
  host: api.messente.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Messente Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Messente, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Messente
provider_slug: messente
slug: messente-domain-security
source_filename: messente-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: messente.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:06:16 2027 GMT\n  hsts: false\n- host: api.messente.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:08:29 2027 GMT\n  hsts: null\ndomains:\n- domain: messente.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/messente/security/messente-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- CPaaS
- Messaging
- SMS
- Viber
- WhatsApp
- Verification
- 2FA
---
