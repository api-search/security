---
api_specs:
- filename: nodeping-accounts-api-openapi.yml
  format: yaml
  label: NodePing Accounts API
  slug: nodeping-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-accounts-api-openapi.yml
- filename: nodeping-checks-api-openapi.yml
  format: yaml
  label: NodePing Checks API
  slug: nodeping-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-checks-api-openapi.yml
- filename: nodeping-contacts-api-openapi.yml
  format: yaml
  label: NodePing Contacts API
  slug: nodeping-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-contacts-api-openapi.yml
- filename: nodeping-info-api-openapi.yml
  format: yaml
  label: NodePing Info API
  slug: nodeping-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-info-api-openapi.yml
- filename: nodeping-notifications-api-openapi.yml
  format: yaml
  label: NodePing Notifications API
  slug: nodeping-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-notifications-api-openapi.yml
- filename: nodeping-results-api-openapi.yml
  format: yaml
  label: NodePing Results API
  slug: nodeping-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-results-api-openapi.yml
- filename: nodeping-schedules-api-openapi.yml
  format: yaml
  label: NodePing Schedules API
  slug: nodeping-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-schedules-api-openapi.yml
- filename: nodeping-contact-groups-api-openapi.yml
  format: yaml
  label: NodePing Contact Groups API
  slug: nodeping-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodeping/openapi/nodeping-contact-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:support@nodeping.com"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nodeping.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: nodeping.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: api.nodeping.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NodePing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NodePing, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NodePing
provider_slug: nodeping
slug: nodeping-domain-security
source_filename: nodeping-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nodeping.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\n- host: api.nodeping.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: nodeping.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:support@nodeping.com\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nodeping/security/nodeping-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Monitoring
- Uptime
- Notification
- Software-as-a-Service
---
