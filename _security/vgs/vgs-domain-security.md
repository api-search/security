---
api_specs:
- filename: vgs-aliases-api-openapi.yml
  format: yaml
  label: Very Good Security Aliases API
  slug: vgs-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vgs/openapi/vgs-aliases-api-openapi.yml
- filename: vgs-organizations-api-openapi.yml
  format: yaml
  label: Very Good Security Organizations API
  slug: vgs-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vgs/openapi/vgs-organizations-api-openapi.yml
- filename: vgs-routes-api-openapi.yml
  format: yaml
  label: Very Good Security Routes API
  slug: vgs-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vgs/openapi/vgs-routes-api-openapi.yml
- filename: vgs-vaults-api-openapi.yml
  format: yaml
  label: Very Good Security Vaults API
  slug: vgs-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vgs/openapi/vgs-vaults-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:admin@verygoodsecurity.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verygoodsecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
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
  domain: verygoodvault.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: www.verygoodsecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: api.sandbox.verygoodvault.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: api.live.verygoodvault.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Very Good Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Very Good Security, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Very Good Security
provider_slug: vgs
slug: vgs-domain-security
source_filename: vgs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.verygoodsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sandbox.verygoodvault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\n- host: api.live.verygoodvault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: verygoodsecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:admin@verygoodsecurity.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: verygoodvault.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vgs/security/vgs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Tokenization
- Privacy
- PCI Compliance
- Vault
---
