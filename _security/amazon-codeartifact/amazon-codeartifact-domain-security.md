---
api_specs:
- filename: amazon-codeartifact-domain-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Domain API
  slug: amazon-codeartifact-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-domain-api-openapi.yml
- filename: amazon-codeartifact-domains-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Domains API
  slug: amazon-codeartifact-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-domains-api-openapi.yml
- filename: amazon-codeartifact-package-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Package API
  slug: amazon-codeartifact-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-package-api-openapi.yml
- filename: amazon-codeartifact-repositories-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Repositories API
  slug: amazon-codeartifact-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-repositories-api-openapi.yml
- filename: amazon-codeartifact-repository-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Repository API
  slug: amazon-codeartifact-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-repository-api-openapi.yml
- filename: amazon-codeartifact-authorization-token-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Authorization Token API
  slug: amazon-codeartifact-authorization-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-authorization-token-api-openapi.yml
- filename: amazon-codeartifact-packages-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Packages API
  slug: amazon-codeartifact-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-packages-api-openapi.yml
- filename: amazon-codeartifact-tag-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Tag API
  slug: amazon-codeartifact-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-tag-api-openapi.yml
- filename: amazon-codeartifact-tags-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Tags API
  slug: amazon-codeartifact-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-tags-api-openapi.yml
- filename: amazon-codeartifact-untag-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Untag API
  slug: amazon-codeartifact-untag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-untag-api-openapi.yml
- filename: amazon-codeartifact-operations-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Codeartifact Operations API
  slug: amazon-codeartifact-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-operations-api-openapi.yml
- filename: amazon-codeartifact-package-group-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Codeartifact Package Group API
  slug: amazon-codeartifact-package-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-package-group-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 26 05:01:14 2027 GMT
  host: docs.aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: codeartifact.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon CodeArtifact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon CodeArtifact, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon CodeArtifact
provider_slug: amazon-codeartifact
slug: amazon-codeartifact-domain-security
source_filename: amazon-codeartifact-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: codeartifact.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-codeartifact/security/amazon-codeartifact-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon
- Amazon Web Services
- Artifact Repository
- Package Management
- DevOps
- Software Supply Chain
- npm
- Maven
- PyPI
- NuGet
- Developer Tools
---
