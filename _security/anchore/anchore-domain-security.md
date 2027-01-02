---
api_specs:
- filename: anchore-images-api-openapi.yml
  format: yaml
  label: Anchore Images API
  slug: anchore-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchore/openapi/anchore-images-api-openapi.yml
- filename: anchore-policies-api-openapi.yml
  format: yaml
  label: Anchore Policies API
  slug: anchore-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchore/openapi/anchore-policies-api-openapi.yml
- filename: anchore-registries-api-openapi.yml
  format: yaml
  label: Anchore Registries API
  slug: anchore-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchore/openapi/anchore-registries-api-openapi.yml
- filename: anchore-sbom-api-openapi.yml
  format: yaml
  label: Anchore SBOM API
  slug: anchore-sbom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchore/openapi/anchore-sbom-api-openapi.yml
- filename: anchore-subscriptions-api-openapi.yml
  format: yaml
  label: Anchore Subscriptions API
  slug: anchore-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchore/openapi/anchore-subscriptions-api-openapi.yml
- filename: anchore-vulnerabilities-api-openapi.yml
  format: yaml
  label: Anchore Vulnerabilities API
  slug: anchore-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchore/openapi/anchore-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: anchore.com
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
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 23:08:38 2027 GMT
  host: www.anchore.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:08:38 2027 GMT
  host: anchore.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:08:38 2027 GMT
  host: docs.anchore.com
  hsts: false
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
name: Anchore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anchore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Anchore
provider_slug: anchore
slug: anchore-domain-security
source_filename: anchore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anchore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:08:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: anchore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:08:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.anchore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:08:38 2027 GMT\n  hsts: false\ndomains:\n- domain: anchore.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n \
  \ - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anchore/security/anchore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Container Security
- Containers
- SBOM
- Software Supply Chain
- Vulnerability Scanning
---
