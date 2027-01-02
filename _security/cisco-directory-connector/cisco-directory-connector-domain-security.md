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
- bimi: false
  caa:
  - 128 issuewild "identrust.com"
  - 128 iodef "mailto:infosec@cisco.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: webex.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: webexapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: May 20 19:15:59 2027 GMT
  host: help.webex.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 19:13:38 2027 GMT
  host: developer.webex.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 06:12:22 2027 GMT
  host: webexapis.com
  hsts: null
  https: true
  https_record:
    present: false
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: help.webex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 19:15:59 2027 GMT\n  hsts: false\n- host: developer.webex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 19:13:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: webexapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 06:12:22 2027 GMT\n  hsts: null\ndomains:\n- domain: webex.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"identrust.com\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - amazon-ses\n  - google\n  - microsoft\n\
  \  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: webexapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
