---
api_specs:
- filename: cisco-directory-connector-groups-api-openapi.yml
  format: yaml
  label: Cisco Directory Connector Groups API
  slug: cisco-directory-connector-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-directory-connector/openapi/cisco-directory-connector-groups-api-openapi.yml
- filename: cisco-directory-connector-organizations-api-openapi.yml
  format: yaml
  label: Cisco Directory Connector Organizations API
  slug: cisco-directory-connector-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-directory-connector/openapi/cisco-directory-connector-organizations-api-openapi.yml
- filename: cisco-directory-connector-people-api-openapi.yml
  format: yaml
  label: Cisco Directory Connector People API
  slug: cisco-directory-connector-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-directory-connector/openapi/cisco-directory-connector-people-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "identrust.com"
  - 128 issuewild "digicert.com"
  - 128 issuewild "identrust.com"
  - 128 iodef "mailto:infosec@cisco.com"
  - 0 issue "globalsign.com"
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
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cisco Directory Connector Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Directory Connector, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Directory Connector
provider_slug: cisco-directory-connector
slug: cisco-directory-connector-domain-security
source_filename: cisco-directory-connector-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.webex.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 22:17:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: webexapis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 06:12:22 2027 GMT\n  hsts: null\n- host: www.cisco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\ndomains:\n- domain: webex.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"identrust.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n- domain: webexapis.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-directory-connector/security/cisco-directory-connector-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Active Directory
- Directory
- Enterprise
- Identity and Access Management
- LDAP
- Provisioning
- SCIM
- Synchronization
---
