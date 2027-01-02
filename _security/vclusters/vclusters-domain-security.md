---
api_specs:
- filename: vclusters-platform-openapi-generated.yml
  format: yaml
  label: vCluster Platform API
  slug: platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vclusters/openapi/_ae-authored/vclusters-platform-openapi-generated.yml
- filename: vclusters-vcluster-openapi-generated.yml
  format: yaml
  label: vCluster vCluster API
  slug: vcluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vclusters/openapi/_ae-authored/vclusters-vcluster-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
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
- cert_expires: Mar  9 07:53:54 2027 GMT
  host: vcluster.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: vCluster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vCluster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: vCluster
provider_slug: vclusters
slug: vclusters-domain-security
source_filename: vclusters-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vcluster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:53:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vcluster.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vclusters/security/vclusters-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Kubernetes
- Artificial Intelligence
- Multi-Tenant
- Cloud
- Compute
---
