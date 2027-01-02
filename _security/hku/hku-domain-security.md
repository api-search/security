---
api_specs:
- filename: hku-discovery-api-openapi.yml
  format: yaml
  label: University of Hong Kong Discovery API
  slug: hku-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hku/openapi/hku-discovery-api-openapi.yml
- filename: hku-oauth-api-openapi.yml
  format: yaml
  label: University of Hong Kong O Auth API
  slug: hku-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hku/openapi/hku-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "hongkongpost.gov.hk"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hku.hk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hkaf.edu.hk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 03:19:32 2027 GMT
  host: www.hku.hk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: www.hkaf.edu.hk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 23:59:59 2027 GMT
  host: hkafidp.hku.hk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Hong Kong Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Hong Kong, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Hong Kong
provider_slug: hku
slug: hku-domain-security
source_filename: hku-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hku.hk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:19:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.hkaf.edu.hk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: false\n- host: hkafidp.hku.hk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hku.hk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"hongkongpost.gov.hk\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hkaf.edu.hk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hku/security/hku-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Hong Kong
- Identity Federation
- SSO
- Research Data
- Open Access
- Artificial Intelligence
- Research Computing
---
