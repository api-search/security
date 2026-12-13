---
api_specs:
- filename: cisco-control-hub-devices-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Devices API
  slug: cisco-control-hub-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-devices-api-openapi.yml
- filename: cisco-control-hub-licenses-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Licenses API
  slug: cisco-control-hub-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-licenses-api-openapi.yml
- filename: cisco-control-hub-locations-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Locations API
  slug: cisco-control-hub-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-locations-api-openapi.yml
- filename: cisco-control-hub-organizations-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Organizations API
  slug: cisco-control-hub-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-organizations-api-openapi.yml
- filename: cisco-control-hub-people-api-openapi.yml
  format: yaml
  label: Cisco Control Hub People API
  slug: cisco-control-hub-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-people-api-openapi.yml
- filename: cisco-control-hub-workspaces-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Workspaces API
  slug: cisco-control-hub-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-workspaces-api-openapi.yml
- filename: cisco-control-hub-admin-audit-events-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Admin Audit Events API
  slug: cisco-control-hub-admin-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-admin-audit-events-api-openapi.yml
- filename: cisco-control-hub-webex-admin-openapi.yml
  format: yaml
  label: Webex Admin API
  slug: cisco-control-hub-webex-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-webex-admin-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "identrust.com"
  - 128 issuewild "digicert.com"
  - 128 issuewild "identrust.com"
  - 128 iodef "mailto:infosec@cisco.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: webex.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: webexapis.com
  spf: false
hosts:
- cert_expires: May 22 22:17:28 2027 GMT
  host: developer.webex.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 20 06:12:22 2027 GMT
  host: webexapis.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cisco Control Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Control Hub, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Control Hub
provider_slug: cisco-control-hub
slug: cisco-control-hub-domain-security
source_filename: cisco-control-hub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.webex.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 22:17:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: webexapis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 06:12:22 2027 GMT\n  hsts: null\ndomains:\n- domain: webex.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"identrust.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n- domain: webexapis.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-control-hub/security/cisco-control-hub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Administration
- Calling
- Collaboration
- Communications
- Device Management
- Identity and Access Management
- Licenses
- Reporting
- Webex
---
