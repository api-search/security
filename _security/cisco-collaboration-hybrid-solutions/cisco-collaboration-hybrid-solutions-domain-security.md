---
api_specs:
- filename: cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
  format: yaml
  label: Webex Hybrid Services API
  slug: webex-hybrid-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Devices API
  slug: cisco-collaboration-hybrid-solutions-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Memberships API
  slug: cisco-collaboration-hybrid-solutions-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Messages API
  slug: cisco-collaboration-hybrid-solutions-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Rooms API
  slug: cisco-collaboration-hybrid-solutions-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Teams API
  slug: cisco-collaboration-hybrid-solutions-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Webhooks API
  slug: cisco-collaboration-hybrid-solutions-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild "digicert.com"
  - 128 issuewild "identrust.com"
  - 128 iodef "mailto:infosec@cisco.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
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
- bimi: true
  caa:
  - 128 iodef "mailto:infosec@cisco.com"
  - 128 issuewild "identrust.com"
  - 128 issuewild "digicert.com"
  - 0 issue "identrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cisco.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: May 20 19:13:38 2027 GMT
  host: developer.webex.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 03:13:44 2027 GMT
  host: developer.cisco.com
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
name: Cisco Collaboration Hybrid Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Collaboration Hybrid Solutions, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Collaboration Hybrid Solutions
provider_slug: cisco-collaboration-hybrid-solutions
slug: cisco-collaboration-hybrid-solutions-domain-security
source_filename: cisco-collaboration-hybrid-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.webex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 19:13:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developer.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: webexapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 06:12:22 2027 GMT\n  hsts: null\ndomains:\n- domain: webex.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - amazon-ses\n\
  \  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cisco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 issuewild \"digicert.com\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/security/cisco-collaboration-hybrid-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Calling
- Collaboration
- Hybrid Cloud
- Meetings
- Messaging
- Unified Communications
- Webex
---
