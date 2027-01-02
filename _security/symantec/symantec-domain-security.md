---
api_specs:
- filename: symantec-administrators-api-openapi.yml
  format: yaml
  label: Symantec Administrators API
  slug: symantec-administrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-administrators-api-openapi.yml
- filename: symantec-api-version-api-openapi.yml
  format: yaml
  label: Symantec API Version API
  slug: symantec-api-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-api-version-api-openapi.yml
- filename: symantec-authentication-api-openapi.yml
  format: yaml
  label: Symantec Authentication API
  slug: symantec-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-authentication-api-openapi.yml
- filename: symantec-computers-api-openapi.yml
  format: yaml
  label: Symantec Computers API
  slug: symantec-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-computers-api-openapi.yml
- filename: symantec-groups-api-openapi.yml
  format: yaml
  label: Symantec Groups API
  slug: symantec-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: broadcom.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "symantec.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: symantec.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: www.broadcom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: apidocs.securitycloud.symantec.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.sep.securitycloud.symantec.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Symantec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Symantec, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Symantec
provider_slug: symantec
slug: symantec-domain-security
source_filename: symantec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.broadcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.securitycloud.symantec.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sep.securitycloud.symantec.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: broadcom.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: symantec.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"symantec.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/symantec/security/symantec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Broadcom
- Cybersecurity
- DLP
- Endpoint Detection and Response
- Endpoint Security
- Security
- Symantec
- Fortune 500
---
