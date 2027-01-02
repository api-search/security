---
api_specs:
- filename: ppl-london-market-contract-api-openapi.yml
  format: yaml
  label: PPL Contract API
  slug: ppl-london-market-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-contract-api-openapi.yml
- filename: ppl-london-market-document-api-openapi.yml
  format: yaml
  label: PPL Document API
  slug: ppl-london-market-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-document-api-openapi.yml
- filename: ppl-london-market-notification-api-openapi.yml
  format: yaml
  label: PPL Notification API
  slug: ppl-london-market-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-notification-api-openapi.yml
- filename: ppl-london-market-organisation-api-openapi.yml
  format: yaml
  label: PPL Organisation API
  slug: ppl-london-market-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-organisation-api-openapi.yml
- filename: ppl-london-market-participation-api-openapi.yml
  format: yaml
  label: PPL Participation API
  slug: ppl-london-market-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-participation-api-openapi.yml
- filename: ppl-london-market-placement-api-openapi.yml
  format: yaml
  label: PPL Placement API
  slug: ppl-london-market-placement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-placement-api-openapi.yml
- filename: ppl-london-market-programme-api-openapi.yml
  format: yaml
  label: PPL Programme API
  slug: ppl-london-market-programme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-programme-api-openapi.yml
- filename: ppl-london-market-section-api-openapi.yml
  format: yaml
  label: PPL Section API
  slug: ppl-london-market-section-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-section-api-openapi.yml
- filename: ppl-london-market-submission-api-openapi.yml
  format: yaml
  label: PPL Submission API
  slug: ppl-london-market-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-submission-api-openapi.yml
- filename: ppl-london-market-transaction-api-openapi.yml
  format: yaml
  label: PPL Transaction API
  slug: ppl-london-market-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-transaction-api-openapi.yml
- filename: ppl-london-market-health-api-openapi.yml
  format: yaml
  label: Placing Platform Limited Health API
  slug: ppl-london-market-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-health-api-openapi.yml
- filename: ppl-london-market-negotiation-api-openapi.yml
  format: yaml
  label: Placing Platform Limited Negotiation API
  slug: ppl-london-market-negotiation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-negotiation-api-openapi.yml
- filename: ppl-london-market-version-api-openapi.yml
  format: yaml
  label: Placing Platform Limited Version API
  slug: ppl-london-market-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppl-london-market/openapi/ppl-london-market-version-api-openapi.yml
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
  domain: placingplatformlimited.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pplnextgen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: placingplatformlimited.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: developer.pplnextgen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 11:03:20 2027 GMT
  host: api.londonmarketgroup.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Placing Platform Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Placing Platform Limited, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Placing Platform Limited
provider_slug: ppl-london-market
slug: ppl-london-market-domain-security
source_filename: ppl-london-market-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: placingplatformlimited.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: developer.pplnextgen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.londonmarketgroup.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  2 11:03:20 2027 GMT\n  hsts: null\ndomains:\n- domain: placingplatformlimited.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pplnextgen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ppl-london-market/security/ppl-london-market-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- United Kingdom
- London Market
- Lloyd's of London
- Reinsurance
- Commercial Insurance
- Brokerage
- Underwriting
- Placement
- Market Infrastructure
- ACORD
- Electronic Placing
---
