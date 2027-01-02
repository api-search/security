---
api_specs:
- filename: carbon-arc-block-api-openapi.yml
  format: yaml
  label: Carbon Arc Block API
  slug: carbon-arc-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-block-api-openapi.yml
- filename: carbon-arc-bucket-access-api-openapi.yml
  format: yaml
  label: Carbon Arc Bucket Access API
  slug: carbon-arc-bucket-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-bucket-access-api-openapi.yml
- filename: carbon-arc-catalog-api-openapi.yml
  format: yaml
  label: Carbon Arc Catalog API
  slug: carbon-arc-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-catalog-api-openapi.yml
- filename: carbon-arc-clients-api-openapi.yml
  format: yaml
  label: Carbon Arc Clients API
  slug: carbon-arc-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-clients-api-openapi.yml
- filename: carbon-arc-data-library-api-openapi.yml
  format: yaml
  label: Carbon Arc Data Library API
  slug: carbon-arc-data-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-data-library-api-openapi.yml
- filename: carbon-arc-explore-use-cases-api-openapi.yml
  format: yaml
  label: Carbon Arc Explore Use Cases API
  slug: carbon-arc-explore-use-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-explore-use-cases-api-openapi.yml
- filename: carbon-arc-framework-api-openapi.yml
  format: yaml
  label: Carbon Arc Framework API
  slug: carbon-arc-framework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-framework-api-openapi.yml
- filename: carbon-arc-ontology-api-openapi.yml
  format: yaml
  label: Carbon Arc Ontology API
  slug: carbon-arc-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-ontology-api-openapi.yml
- filename: carbon-arc-ontology-internal-api-openapi.yml
  format: yaml
  label: Carbon Arc Ontology Internal API
  slug: carbon-arc-ontology-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-ontology-internal-api-openapi.yml
- filename: carbon-arc-polaris-api-openapi.yml
  format: yaml
  label: Carbon Arc Polaris API
  slug: carbon-arc-polaris-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-polaris-api-openapi.yml
- filename: carbon-arc-prisms-api-openapi.yml
  format: yaml
  label: Carbon Arc Prisms API
  slug: carbon-arc-prisms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-prisms-api-openapi.yml
- filename: carbon-arc-public-api-openapi.yml
  format: yaml
  label: Carbon Arc Public API
  slug: carbon-arc-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-public-api-openapi.yml
- filename: carbon-arc-research-api-openapi.yml
  format: yaml
  label: Carbon Arc Research API
  slug: carbon-arc-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-research-api-openapi.yml
- filename: carbon-arc-tracking-api-openapi.yml
  format: yaml
  label: Carbon Arc Tracking API
  slug: carbon-arc-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-tracking-api-openapi.yml
- filename: carbon-arc-transcripts-api-openapi.yml
  format: yaml
  label: Carbon Arc Transcripts API
  slug: carbon-arc-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbon-arc/openapi/carbon-arc-transcripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carbonarc.co
  mta_sts: false
  mx: 1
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
  - miro
  - notion
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carbonarc.ai
  mta_sts: false
  mx: 1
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
  - stripe
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.carbonarc.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: docs.carbonarc.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: api.carbonarc.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Carbon Arc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carbon Arc, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Carbon Arc
provider_slug: carbon-arc
slug: carbon-arc-domain-security
source_filename: carbon-arc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carbonarc.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.carbonarc.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.carbonarc.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: carbonarc.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: carbonarc.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbon-arc/security/carbon-arc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Infrastructure
- Platform
- MLOps
- Enterprise
---
