---
api_specs:
- filename: cisco-secure-client-authentication-api-openapi.yml
  format: yaml
  label: Cisco Secure Client Authentication API
  slug: cisco-secure-client-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-secure-client/openapi/cisco-secure-client-authentication-api-openapi.yml
- filename: cisco-secure-client-devices-api-openapi.yml
  format: yaml
  label: Cisco Secure Client Devices API
  slug: cisco-secure-client-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-secure-client/openapi/cisco-secure-client-devices-api-openapi.yml
- filename: cisco-secure-client-hosts-api-openapi.yml
  format: yaml
  label: Cisco Secure Client Hosts API
  slug: cisco-secure-client-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-secure-client/openapi/cisco-secure-client-hosts-api-openapi.yml
- filename: cisco-secure-client-networkobjects-api-openapi.yml
  format: yaml
  label: Cisco Secure Client NetworkObjects API
  slug: cisco-secure-client-networkobjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-secure-client/openapi/cisco-secure-client-networkobjects-api-openapi.yml
- filename: cisco-secure-client-access-policies-api-openapi.yml
  format: yaml
  label: Cisco Secure Client Access Policies API
  slug: cisco-secure-client-access-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-secure-client/openapi/cisco-secure-client-access-policies-api-openapi.yml
- filename: cisco-secure-client-access-rules-api-openapi.yml
  format: yaml
  label: Cisco Secure Client Access Rules API
  slug: cisco-secure-client-access-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-secure-client/openapi/cisco-secure-client-access-rules-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 128 issuewild "ssl.com"
  - 128 issuewild "identrust.com"
  - 128 issuewild "digicert.com"
  - 0 issue "pki.goog"
  - 128 iodef "mailto:infosec@cisco.com"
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
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "quovadisglobal.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: umbrella.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
hosts:
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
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
- cert_expires: Mar 13 13:12:15 2027 GMT
  host: api.umbrella.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cisco Secure Client Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Secure Client, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Secure Client
provider_slug: cisco-secure-client
slug: cisco-secure-client-domain-security
source_filename: cisco-secure-client-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\n- host: developer.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.umbrella.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:12:15 2027 GMT\n  hsts: null\ndomains:\n- domain: cisco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 128 issuewild \"ssl.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 issuewild \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: umbrella.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-secure-client/security/cisco-secure-client-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Endpoint Security
- Remote Access
- Security
- VPN
- Zero Trust
---
