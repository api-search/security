---
api_specs:
- filename: singularity-net-channels-api-openapi.yml
  format: yaml
  label: SingularityNET Channels API
  slug: singularity-net-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-net/openapi/singularity-net-channels-api-openapi.yml
- filename: singularity-net-organizations-api-openapi.yml
  format: yaml
  label: SingularityNET Organizations API
  slug: singularity-net-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-net/openapi/singularity-net-organizations-api-openapi.yml
- filename: singularity-net-service-groups-api-openapi.yml
  format: yaml
  label: SingularityNET Service Groups API
  slug: singularity-net-service-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-net/openapi/singularity-net-service-groups-api-openapi.yml
- filename: singularity-net-services-api-openapi.yml
  format: yaml
  label: SingularityNET Services API
  slug: singularity-net-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-net/openapi/singularity-net-services-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "singularitynet.io"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: singularitynet.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jan 13 15:07:36 2027 GMT
  host: www.singularitynet.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 11:57:49 2027 GMT
  host: dev.singularitynet.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 11:57:49 2027 GMT
  host: marketplace.singularitynet.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SingularityNET Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SingularityNET, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SingularityNET
provider_slug: singularity-net
slug: singularity-net-domain-security
source_filename: singularity-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.singularitynet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 15:07:36 2027 GMT\n  hsts: false\n- host: dev.singularitynet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 11:57:49 2027 GMT\n  hsts: false\n- host: marketplace.singularitynet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 11:57:49 2027 GMT\n  hsts: false\ndomains:\n- domain: singularitynet.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"singularitynet.io\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/singularity-net/security/singularity-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Blockchain
- Decentralized AI
- AI Marketplace
- Web3
---
