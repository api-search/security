---
api_specs:
- filename: princeton-art-museum-api-openapi.yml
  format: yaml
  label: Princeton University Art Museum API
  slug: art-museum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-art-museum-api-openapi.yml
- filename: princeton-article-api-openapi.yml
  format: yaml
  label: Princeton University Article API
  slug: princeton-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-article-api-openapi.yml
- filename: princeton-banner-api-openapi.yml
  format: yaml
  label: Princeton University Banner API
  slug: princeton-banner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-banner-api-openapi.yml
- filename: princeton-best-bets-api-openapi.yml
  format: yaml
  label: Princeton University Best Bets API
  slug: princeton-best-bets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-best-bets-api-openapi.yml
- filename: princeton-catalog-api-openapi.yml
  format: yaml
  label: Princeton University Catalog API
  slug: princeton-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-catalog-api-openapi.yml
- filename: princeton-dpul-api-openapi.yml
  format: yaml
  label: Princeton University Dpul API
  slug: princeton-dpul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-dpul-api-openapi.yml
- filename: princeton-findingaids-api-openapi.yml
  format: yaml
  label: Princeton University Findingaids API
  slug: princeton-findingaids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-findingaids-api-openapi.yml
- filename: princeton-journals-api-openapi.yml
  format: yaml
  label: Princeton University Journals API
  slug: princeton-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-journals-api-openapi.yml
- filename: princeton-libanswers-api-openapi.yml
  format: yaml
  label: Princeton University Libanswers API
  slug: princeton-libanswers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-libanswers-api-openapi.yml
- filename: princeton-libguides-api-openapi.yml
  format: yaml
  label: Princeton University Libguides API
  slug: princeton-libguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-libguides-api-openapi.yml
- filename: princeton-library-databases-api-openapi.yml
  format: yaml
  label: Princeton University Library Databases API
  slug: princeton-library-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-library-databases-api-openapi.yml
- filename: princeton-library-staff-api-openapi.yml
  format: yaml
  label: Princeton University Library Staff API
  slug: princeton-library-staff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-library-staff-api-openapi.yml
- filename: princeton-library-website-api-openapi.yml
  format: yaml
  label: Princeton University Library Website API
  slug: princeton-library-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-library-website-api-openapi.yml
- filename: princeton-makers-api-openapi.yml
  format: yaml
  label: Princeton University Makers API
  slug: princeton-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-makers-api-openapi.yml
- filename: princeton-objects-api-openapi.yml
  format: yaml
  label: Princeton University Objects API
  slug: princeton-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-objects-api-openapi.yml
- filename: princeton-packages-api-openapi.yml
  format: yaml
  label: Princeton University Packages API
  slug: princeton-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-packages-api-openapi.yml
- filename: princeton-pulmap-api-openapi.yml
  format: yaml
  label: Princeton University Pulmap API
  slug: princeton-pulmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-pulmap-api-openapi.yml
- filename: princeton-search-api-openapi.yml
  format: yaml
  label: Princeton University Search API
  slug: princeton-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/princeton/openapi/princeton-search-api-openapi.yml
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
  domain: princeton.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - github
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 23 06:01:57 2027 GMT
  host: www.princeton.edu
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
- cert_expires: May 30 01:27:09 2027 GMT
  host: allsearch-api.princeton.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 16:39:32 2027 GMT
  host: api.princeton.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Princeton University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Princeton University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Princeton University
provider_slug: princeton
slug: princeton-domain-security
source_filename: princeton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.princeton.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:01:57 2027 GMT\n  hsts: null\n- host: allsearch-api.princeton.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 01:27:09 2027 GMT\n  hsts: false\n- host: api.princeton.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 29 16:39:32 2027 GMT\n  hsts: false\ndomains:\n- domain: princeton.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - github\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/princeton/security/princeton-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- Ivy League
- United States
- New Jersey
- Research Library
- Research Data
- Open Data
- Digital Collections
- Identity Federation
- Museums
---
