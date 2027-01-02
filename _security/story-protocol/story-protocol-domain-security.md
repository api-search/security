---
api_specs:
- filename: story-protocol-collections-api-openapi.yml
  format: yaml
  label: Story Protocol Collections API
  slug: story-protocol-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-collections-api-openapi.yml
- filename: story-protocol-disputes-api-openapi.yml
  format: yaml
  label: Story Protocol Disputes API
  slug: story-protocol-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-disputes-api-openapi.yml
- filename: story-protocol-ipassets-api-openapi.yml
  format: yaml
  label: Story Protocol IPAssets API
  slug: story-protocol-ipassets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-ipassets-api-openapi.yml
- filename: story-protocol-iplicenseterms-api-openapi.yml
  format: yaml
  label: Story Protocol IPLicenseTerms API
  slug: story-protocol-iplicenseterms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-iplicenseterms-api-openapi.yml
- filename: story-protocol-licenses-api-openapi.yml
  format: yaml
  label: Story Protocol Licenses API
  slug: story-protocol-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-licenses-api-openapi.yml
- filename: story-protocol-licensetemplates-api-openapi.yml
  format: yaml
  label: Story Protocol LicenseTemplates API
  slug: story-protocol-licensetemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-licensetemplates-api-openapi.yml
- filename: story-protocol-licenseterms-api-openapi.yml
  format: yaml
  label: Story Protocol LicenseTerms API
  slug: story-protocol-licenseterms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-licenseterms-api-openapi.yml
- filename: story-protocol-licensetokens-api-openapi.yml
  format: yaml
  label: Story Protocol LicenseTokens API
  slug: story-protocol-licensetokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-licensetokens-api-openapi.yml
- filename: story-protocol-modules-api-openapi.yml
  format: yaml
  label: Story Protocol Modules API
  slug: story-protocol-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-modules-api-openapi.yml
- filename: story-protocol-permissions-api-openapi.yml
  format: yaml
  label: Story Protocol Permissions API
  slug: story-protocol-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-permissions-api-openapi.yml
- filename: story-protocol-royalties-api-openapi.yml
  format: yaml
  label: Story Protocol Royalties API
  slug: story-protocol-royalties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-royalties-api-openapi.yml
- filename: story-protocol-transactions-api-openapi.yml
  format: yaml
  label: Story Protocol Transactions API
  slug: story-protocol-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-transactions-api-openapi.yml
- filename: story-protocol-ip-group-api-openapi.yml
  format: yaml
  label: Story Protocol IP Group API
  slug: story-protocol-ip-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/story-protocol/openapi/story-protocol-ip-group-api-openapi.yml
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
  domain: story.foundation
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: storyapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 12:52:16 2027 GMT
  host: story.foundation
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: docs.story.foundation
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- cert_expires: Feb 16 07:59:56 2027 GMT
  host: api.storyapis.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Story Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Story Protocol, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Story Protocol
provider_slug: story-protocol
slug: story-protocol-domain-security
source_filename: story-protocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: story.foundation\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:52:16 2027 GMT\n  hsts: null\n- host: docs.story.foundation\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: api.storyapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:59:56 2027 GMT\n  hsts: null\ndomains:\n- domain: story.foundation\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 5\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: storyapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/story-protocol/security/story-protocol-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Blockchain
- Intellectual Property
- Licensing
- Royalties
- Web3
- NFT
- Developer Tools
---
