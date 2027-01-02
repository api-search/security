---
api_specs:
- filename: mithril-api-keys-api-openapi.yml
  format: yaml
  label: Mithril API Keys API
  slug: mithril-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-api-keys-api-openapi.yml
- filename: mithril-image-versions-api-openapi.yml
  format: yaml
  label: Mithril image versions API
  slug: mithril-image-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-image-versions-api-openapi.yml
- filename: mithril-instance-types-api-openapi.yml
  format: yaml
  label: Mithril instance types API
  slug: mithril-instance-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-instance-types-api-openapi.yml
- filename: mithril-instances-api-openapi.yml
  format: yaml
  label: Mithril Instances API
  slug: mithril-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-instances-api-openapi.yml
- filename: mithril-kubernetes-clusters-api-openapi.yml
  format: yaml
  label: Mithril kubernetes clusters API
  slug: mithril-kubernetes-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-kubernetes-clusters-api-openapi.yml
- filename: mithril-lifecycle-scripts-api-openapi.yml
  format: yaml
  label: Mithril lifecycle scripts API
  slug: mithril-lifecycle-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-lifecycle-scripts-api-openapi.yml
- filename: mithril-pricing-api-openapi.yml
  format: yaml
  label: Mithril Pricing API
  slug: mithril-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-pricing-api-openapi.yml
- filename: mithril-profile-api-openapi.yml
  format: yaml
  label: Mithril Profile API
  slug: mithril-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-profile-api-openapi.yml
- filename: mithril-projects-api-openapi.yml
  format: yaml
  label: Mithril Projects API
  slug: mithril-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-projects-api-openapi.yml
- filename: mithril-quotas-api-openapi.yml
  format: yaml
  label: Mithril Quotas API
  slug: mithril-quotas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-quotas-api-openapi.yml
- filename: mithril-reservations-api-openapi.yml
  format: yaml
  label: Mithril Reservations API
  slug: mithril-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-reservations-api-openapi.yml
- filename: mithril-spot-api-openapi.yml
  format: yaml
  label: Mithril Spot API
  slug: mithril-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-spot-api-openapi.yml
- filename: mithril-ssh-keys-api-openapi.yml
  format: yaml
  label: Mithril SSH Keys API
  slug: mithril-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-ssh-keys-api-openapi.yml
- filename: mithril-volumes-api-openapi.yml
  format: yaml
  label: Mithril Volumes API
  slug: mithril-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mithril/openapi/mithril-volumes-api-openapi.yml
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
  domain: mithril.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
  - stripe
hosts:
- cert_expires: Feb 12 03:23:20 2027 GMT
  host: mithril.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 02:24:33 2027 GMT
  host: docs.mithril.ai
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
- cert_expires: Jan  3 19:12:50 2027 GMT
  host: api.mithril.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mithril Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mithril, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mithril
provider_slug: mithril
slug: mithril-domain-security
source_filename: mithril-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mithril.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:23:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mithril.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:24:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mithril.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 19:12:50 2027 GMT\n  hsts: null\ndomains:\n- domain: mithril.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mithril/security/mithril-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GPU Cloud
- AI Infrastructure
- Machine Learning
- Cloud Computing
- Compute
- Spot Instances
- Kubernetes
- GPU
---
