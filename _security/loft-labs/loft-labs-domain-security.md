---
api_specs:
- filename: loft-labs-healthz-api-openapi.yml
  format: yaml
  label: Loft Labs Healthz API
  slug: loft-labs-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loft-labs/openapi/loft-labs-healthz-api-openapi.yml
- filename: loft-labs-kubernetes-api-openapi.yml
  format: yaml
  label: Loft Labs Kubernetes API
  slug: loft-labs-kubernetes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loft-labs/openapi/loft-labs-kubernetes-api-openapi.yml
- filename: loft-labs-loft-labs-api-api-openapi.yml
  format: yaml
  label: Loft Labs Loft Labs API
  slug: loft-labs-loft-labs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loft-labs/openapi/loft-labs-loft-labs-api-api-openapi.yml
- filename: loft-labs-loft-sh-api-openapi.yml
  format: yaml
  label: Loft Labs Loft Sh API
  slug: loft-labs-loft-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loft-labs/openapi/loft-labs-loft-sh-api-openapi.yml
- filename: loft-labs-node-api-openapi.yml
  format: yaml
  label: Loft Labs Node API
  slug: loft-labs-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loft-labs/openapi/loft-labs-node-api-openapi.yml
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
  domain: loft.sh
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
  - cisco
  - google
  - microsoft
  - notion
  - openai
  - slack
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
  domain: vcluster.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  8 18:33:49 2027 GMT
  host: www.loft.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 07:53:54 2027 GMT
  host: www.vcluster.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Loft Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loft Labs, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Loft Labs
provider_slug: loft-labs
slug: loft-labs-domain-security
source_filename: loft-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.loft.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:33:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.vcluster.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:53:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: loft.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vcluster.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loft-labs/security/loft-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cloud
- Kubernetes
- Multi-Tenant
- Infrastructure
---
