---
api_specs:
- filename: sourcepoint-gdpr-reporting-api-api-openapi.yml
  format: yaml
  label: Sourcepoint GDPR reporting API
  slug: sourcepoint-gdpr-reporting-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-gdpr-reporting-api-api-openapi.yml
- filename: sourcepoint-gdpr-tcf-end-user-consent-status-api-openapi.yml
  format: yaml
  label: Sourcepoint GDPR TCF end-user consent status API
  slug: sourcepoint-gdpr-tcf-end-user-consent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-gdpr-tcf-end-user-consent-status-api-openapi.yml
- filename: sourcepoint-gdpr-tcf-vendor-list-api-openapi.yml
  format: yaml
  label: Sourcepoint GDPR TCF vendor list API
  slug: sourcepoint-gdpr-tcf-vendor-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-gdpr-tcf-vendor-list-api-openapi.yml
- filename: sourcepoint-preferences-end-user-history-api-openapi.yml
  format: yaml
  label: Sourcepoint Preferences end-user history API
  slug: sourcepoint-preferences-end-user-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-preferences-end-user-history-api-openapi.yml
- filename: sourcepoint-u-s-multi-state-privacy-end-user-consent-status-api-openapi.yml
  format: yaml
  label: Sourcepoint U.S. Multi-State Privacy end-user consent status API
  slug: sourcepoint-u-s-multi-state-privacy-end-user-consent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-u-s-multi-state-privacy-end-user-consent-status-api-openapi.yml
- filename: sourcepoint-u-s-multi-state-privacy-reporting-api-api-openapi.yml
  format: yaml
  label: Sourcepoint U.S. Multi-State Privacy reporting API
  slug: sourcepoint-u-s-multi-state-privacy-reporting-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-u-s-multi-state-privacy-reporting-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sourcepoint.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 20 16:27:35 2027 GMT
  host: www.sourcepoint.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:42:40 2027 GMT
  host: docs.sourcepoint.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: sourcepoint-public-api.readme.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sourcepoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sourcepoint, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sourcepoint
provider_slug: sourcepoint
slug: sourcepoint-domain-security
source_filename: sourcepoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sourcepoint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:27:35 2027 GMT\n  hsts: false\n- host: docs.sourcepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:42:40 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: sourcepoint-public-api.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sourcepoint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n \
  \ - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcepoint/security/sourcepoint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Privacy
- Consent Management
- Consent Management Platform
- CMP
- GDPR
- CCPA
- LGPD
- IAB TCF
- IAB GPP
- USNAT
- DSAR
- Adblock Recovery
- Compliance Monitoring
- Publisher Technology
- AdTech
- MarTech
- Privacy Engineering
- CTV
- OTT
- Mobile SDK
- Web SDK
---
