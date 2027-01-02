---
api_specs:
- filename: amazee-io-auth-api-openapi.yml
  format: yaml
  label: amazee.io Auth API
  slug: amazee-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-auth-api-openapi.yml
- filename: amazee-io-health-api-openapi.yml
  format: yaml
  label: amazee.io Health API
  slug: amazee-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-health-api-openapi.yml
- filename: amazee-io-public-api-openapi.yml
  format: yaml
  label: amazee.io Public API
  slug: amazee-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-public-api-openapi.yml
- filename: amazee-io-system-api-openapi.yml
  format: yaml
  label: amazee.io System API
  slug: amazee-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  - 128 issue "pki.goog"
  - 128 issue "sectigo.com"
  - 128 issuewild "sectigo.com"
  - 0 iodef "mailto:technology+iodef@amazee.io"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazee.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - slack
- bimi: false
  caa:
  - 128 issue "letsencrypt.org;validationmethods=http-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/237049520"
  - 128 issuewild ";"
  - 0 iodef "mailto:technology+iodef@amazee.io"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lagoon.sh
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 16:42:55 2027 GMT
  host: amazee.io
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:02:48 2027 GMT
  host: docs.lagoon.sh
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 20:43:17 2027 GMT
  host: api.amazeeio.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: amazee.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for amazee.io, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: amazee.io
provider_slug: amazee-io
slug: amazee-io-domain-security
source_filename: amazee-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amazee.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:42:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: docs.lagoon.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:02:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.amazeeio.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:43:17 2027 GMT\n  hsts: null\ndomains:\n- domain: amazee.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"pki.goog\"\n  - 128 issue \"sectigo.com\"\n  - 128 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:technology+iodef@amazee.io\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n \
  \ - google\n  - microsoft\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lagoon.sh\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org;validationmethods=http-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/237049520\"\n  - 128 issuewild \";\"\n  - 0 iodef \"mailto:technology+iodef@amazee.io\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazee-io/security/amazee-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hosting
- Kubernetes
- Drupal
- Open Source
- Platform-as-a-Service
- AI Gateway
- GraphQL
---
