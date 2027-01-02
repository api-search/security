---
api_specs:
- filename: ketch-io-configuration-api-openapi.yml
  format: yaml
  label: Ketch Configuration API
  slug: ketch-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ketch-io/openapi/ketch-io-configuration-api-openapi.yml
- filename: ketch-io-consent-api-openapi.yml
  format: yaml
  label: Ketch Consent API
  slug: ketch-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ketch-io/openapi/ketch-io-consent-api-openapi.yml
- filename: ketch-io-preferences-api-openapi.yml
  format: yaml
  label: Ketch Preferences API
  slug: ketch-io-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ketch-io/openapi/ketch-io-preferences-api-openapi.yml
- filename: ketch-io-rights-api-openapi.yml
  format: yaml
  label: Ketch Rights API
  slug: ketch-io-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ketch-io/openapi/ketch-io-rights-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:caa-reporting@ketch.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ketch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa:
  - 0 iodef "mailto:caa-reporting@ketch.com"
  - 0 issue "certainly.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "certainly.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ketchapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 12 22:56:53 2027 GMT
  host: www.ketch.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 16:17:18 2027 GMT
  host: docs.ketch.com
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
- cert_expires: Jan 10 22:53:20 2027 GMT
  host: global.ketchapi.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ketch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ketch, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ketch
provider_slug: ketch-io
slug: ketch-io-domain-security
source_filename: ketch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ketch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 22:56:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: docs.ketch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: global.ketchapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 22:53:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: ketch.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0\
  \ iodef \"mailto:caa-reporting@ketch.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ketchapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caa-reporting@ketch.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ketch-io/security/ketch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ketch
- Privacy
- Consent
- Preference Management
- DSR
- Data Mapping
- AI Governance
- GDPR
- CCPA
- SDK
- Mobile
- Web
---
