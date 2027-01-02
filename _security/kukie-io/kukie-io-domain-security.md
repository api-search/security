---
api_specs:
- filename: kukie-io-accessibility-widget-api-openapi.yml
  format: yaml
  label: Kukie.io Accessibility widget API
  slug: kukie-io-accessibility-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-accessibility-widget-api-openapi.yml
- filename: kukie-io-account-api-openapi.yml
  format: yaml
  label: Kukie.io Account API
  slug: kukie-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-account-api-openapi.yml
- filename: kukie-io-banner-api-openapi.yml
  format: yaml
  label: Kukie.io Banner API
  slug: kukie-io-banner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-banner-api-openapi.yml
- filename: kukie-io-consent-api-openapi.yml
  format: yaml
  label: Kukie.io Consent API
  slug: kukie-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-consent-api-openapi.yml
- filename: kukie-io-cookies-api-openapi.yml
  format: yaml
  label: Kukie.io Cookies API
  slug: kukie-io-cookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-cookies-api-openapi.yml
- filename: kukie-io-events-api-openapi.yml
  format: yaml
  label: Kukie.io Events API
  slug: kukie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-events-api-openapi.yml
- filename: kukie-io-kukie-io-api-api-openapi.yml
  format: yaml
  label: Kukie.io Kukie.io API
  slug: kukie-io-kukie-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-kukie-io-api-api-openapi.yml
- filename: kukie-io-openapi-json-api-openapi.yml
  format: yaml
  label: Kukie.io Openapi.json API
  slug: kukie-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-openapi-json-api-openapi.yml
- filename: kukie-io-region-rules-api-openapi.yml
  format: yaml
  label: Kukie.io Region rules API
  slug: kukie-io-region-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-region-rules-api-openapi.yml
- filename: kukie-io-scan-reports-api-openapi.yml
  format: yaml
  label: Kukie.io Scan reports API
  slug: kukie-io-scan-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-scan-reports-api-openapi.yml
- filename: kukie-io-scans-api-openapi.yml
  format: yaml
  label: Kukie.io Scans API
  slug: kukie-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-scans-api-openapi.yml
- filename: kukie-io-sites-api-openapi.yml
  format: yaml
  label: Kukie.io Sites API
  slug: kukie-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-sites-api-openapi.yml
- filename: kukie-io-webhooks-api-openapi.yml
  format: yaml
  label: Kukie.io Webhooks API
  slug: kukie-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:support@kukie.io"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kukie.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 18 10:47:26 2027 GMT
  host: kukie.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kukie.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kukie.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kukie.io
provider_slug: kukie-io
slug: kukie-io-domain-security
source_filename: kukie-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kukie.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 10:47:26 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: kukie.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:support@kukie.io\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kukie-io/security/kukie-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cookie Consent
- GDPR
- CCPA
- Consent Management
- Privacy
- Cookie Scanner
- Analytics
---
