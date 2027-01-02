---
api_specs:
- filename: frankieone-audit-api-openapi.yml
  format: yaml
  label: FrankieOne Audit API
  slug: frankieone-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-audit-api-openapi.yml
- filename: frankieone-hostedurl-api-openapi.yml
  format: yaml
  label: FrankieOne HostedURL API
  slug: frankieone-hostedurl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-hostedurl-api-openapi.yml
- filename: frankieone-idv-api-openapi.yml
  format: yaml
  label: FrankieOne IDV API
  slug: frankieone-idv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-idv-api-openapi.yml
- filename: frankieone-individual-documents-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Documents API
  slug: frankieone-individual-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-documents-api-openapi.yml
- filename: frankieone-individual-entities-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Entities API
  slug: frankieone-individual-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-entities-api-openapi.yml
- filename: frankieone-individual-entity-elements-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Entity Elements API
  slug: frankieone-individual-entity-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-entity-elements-api-openapi.yml
- filename: frankieone-individual-profiles-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Profiles API
  slug: frankieone-individual-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-profiles-api-openapi.yml
- filename: frankieone-individual-results-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Results API
  slug: frankieone-individual-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-results-api-openapi.yml
- filename: frankieone-individual-risks-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Risks API
  slug: frankieone-individual-risks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-risks-api-openapi.yml
- filename: frankieone-individual-workflows-api-openapi.yml
  format: yaml
  label: FrankieOne Individual Workflows API
  slug: frankieone-individual-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-individual-workflows-api-openapi.yml
- filename: frankieone-matchlists-api-openapi.yml
  format: yaml
  label: FrankieOne Matchlists API
  slug: frankieone-matchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-matchlists-api-openapi.yml
- filename: frankieone-monitoring-api-openapi.yml
  format: yaml
  label: FrankieOne Monitoring API
  slug: frankieone-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-monitoring-api-openapi.yml
- filename: frankieone-search-api-openapi.yml
  format: yaml
  label: FrankieOne Search API
  slug: frankieone-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankieone/openapi/frankieone-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:domains@frankieone.com"
  - 0 issue "certainly.com"
  - 0 issue "amazon.com"
  - 0 issue "www.digicert.com"
  - 0 issue "docusign.fr"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: frankieone.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: frankie.one
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 11:59:16 2027 GMT
  host: www.frankieone.com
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
- cert_expires: Jan 25 21:53:46 2027 GMT
  host: docs.frankieone.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 11:49:04 2027 GMT
  host: api.frankie.one
  hsts: null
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
name: FrankieOne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FrankieOne, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FrankieOne
provider_slug: frankieone
slug: frankieone-domain-security
source_filename: frankieone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.frankieone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:59:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.frankieone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:53:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.frankie.one\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:49:04 2027 GMT\n  hsts: null\ndomains:\n- domain: frankieone.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:domains@frankieone.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"amazon.com\"\n\
  \  - 0 issue \"www.digicert.com\"\n  - 0 issue \"docusign.fr\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: frankie.one\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frankieone/security/frankieone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity Verification
- KYC
- KYB
- AML
- Fraud Prevention
- Compliance
---
