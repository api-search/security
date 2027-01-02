---
api_specs:
- filename: apache-http-configuration-api-openapi.yml
  format: yaml
  label: Apache HttpComponents Configuration API
  slug: apache-http-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-http/openapi/apache-http-configuration-api-openapi.yml
- filename: apache-http-requests-api-openapi.yml
  format: yaml
  label: Apache HttpComponents Requests API
  slug: apache-http-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-http/openapi/apache-http-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: hc.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache HttpComponents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache HttpComponents, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache HttpComponents
provider_slug: apache-http
slug: apache-http-domain-security
source_filename: apache-http-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hc.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-http/security/apache-http-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- HTTP Client
- Java
- Open Source
- SDK
---
