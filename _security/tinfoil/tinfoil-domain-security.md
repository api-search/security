---
api_specs:
- filename: tinfoil-access-api-openapi.yml
  format: yaml
  label: Tinfoil Access API
  slug: tinfoil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-access-api-openapi.yml
- filename: tinfoil-account-api-openapi.yml
  format: yaml
  label: Tinfoil Account API
  slug: tinfoil-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-account-api-openapi.yml
- filename: tinfoil-api-keys-api-openapi.yml
  format: yaml
  label: Tinfoil API keys API
  slug: tinfoil-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-api-keys-api-openapi.yml
- filename: tinfoil-bunkers-api-openapi.yml
  format: yaml
  label: Tinfoil Bunkers API
  slug: tinfoil-bunkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-bunkers-api-openapi.yml
- filename: tinfoil-config-registry-api-openapi.yml
  format: yaml
  label: Tinfoil Config registry API
  slug: tinfoil-config-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-config-registry-api-openapi.yml
- filename: tinfoil-container-updates-api-openapi.yml
  format: yaml
  label: Tinfoil Container updates API
  slug: tinfoil-container-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-container-updates-api-openapi.yml
- filename: tinfoil-containers-api-openapi.yml
  format: yaml
  label: Tinfoil Containers API
  slug: tinfoil-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-containers-api-openapi.yml
- filename: tinfoil-github-models-api-openapi.yml
  format: yaml
  label: Tinfoil GitHub & models API
  slug: tinfoil-github-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-github-models-api-openapi.yml
- filename: tinfoil-projects-api-openapi.yml
  format: yaml
  label: Tinfoil Projects API
  slug: tinfoil-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-projects-api-openapi.yml
- filename: tinfoil-secrets-api-openapi.yml
  format: yaml
  label: Tinfoil Secrets API
  slug: tinfoil-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-secrets-api-openapi.yml
- filename: tinfoil-volumes-api-openapi.yml
  format: yaml
  label: Tinfoil Volumes API
  slug: tinfoil-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-volumes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tinfoil.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - stripe
hosts:
- cert_expires: Mar 23 15:21:31 2027 GMT
  host: tinfoil.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tinfoil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tinfoil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tinfoil
provider_slug: tinfoil
slug: tinfoil-domain-security
source_filename: tinfoil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tinfoil.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 15:21:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tinfoil.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tinfoil/security/tinfoil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Confidential Computing
- Privacy
- Inference
- Secure Enclaves
- Attestation
- LLM
- Containers
- AI Agents
---
