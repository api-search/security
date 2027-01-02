---
api_specs:
- filename: untangle-bio-analyze-monte-carlo-api-openapi.yml
  format: yaml
  label: untangle.bio Analyze Monte Carlo API
  slug: untangle-bio-analyze-monte-carlo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-analyze-monte-carlo-api-openapi.yml
- filename: untangle-bio-analyze-sensitivity-api-openapi.yml
  format: yaml
  label: untangle.bio Analyze Sensitivity API
  slug: untangle-bio-analyze-sensitivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-analyze-sensitivity-api-openapi.yml
- filename: untangle-bio-engine-version-api-openapi.yml
  format: yaml
  label: untangle.bio Engine Version API
  slug: untangle-bio-engine-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-engine-version-api-openapi.yml
- filename: untangle-bio-generate-processes-evolutionary-api-openapi.yml
  format: yaml
  label: untangle.bio Generate Processes Evolutionary API
  slug: untangle-bio-generate-processes-evolutionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-generate-processes-evolutionary-api-openapi.yml
- filename: untangle-bio-goal-preflight-api-openapi.yml
  format: yaml
  label: untangle.bio Goal Preflight API
  slug: untangle-bio-goal-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-goal-preflight-api-openapi.yml
- filename: untangle-bio-goal-seek-api-openapi.yml
  format: yaml
  label: untangle.bio Goal Seek API
  slug: untangle-bio-goal-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-goal-seek-api-openapi.yml
- filename: untangle-bio-mixtures-api-openapi.yml
  format: yaml
  label: untangle.bio Mixtures API
  slug: untangle-bio-mixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-mixtures-api-openapi.yml
- filename: untangle-bio-molecules-api-openapi.yml
  format: yaml
  label: untangle.bio Molecules API
  slug: untangle-bio-molecules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-molecules-api-openapi.yml
- filename: untangle-bio-optimization-objectives-api-openapi.yml
  format: yaml
  label: untangle.bio Optimization Objectives API
  slug: untangle-bio-optimization-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-optimization-objectives-api-openapi.yml
- filename: untangle-bio-optimize-flowsheet-api-openapi.yml
  format: yaml
  label: untangle.bio Optimize Flowsheet API
  slug: untangle-bio-optimize-flowsheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-optimize-flowsheet-api-openapi.yml
- filename: untangle-bio-organisms-api-openapi.yml
  format: yaml
  label: untangle.bio Organisms API
  slug: untangle-bio-organisms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-organisms-api-openapi.yml
- filename: untangle-bio-reaction-templates-api-openapi.yml
  format: yaml
  label: untangle.bio Reaction Templates API
  slug: untangle-bio-reaction-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-reaction-templates-api-openapi.yml
- filename: untangle-bio-simulate-fermentation-api-openapi.yml
  format: yaml
  label: untangle.bio Simulate Fermentation API
  slug: untangle-bio-simulate-fermentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-simulate-fermentation-api-openapi.yml
- filename: untangle-bio-simulate-separation-api-openapi.yml
  format: yaml
  label: untangle.bio Simulate Separation API
  slug: untangle-bio-simulate-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-simulate-separation-api-openapi.yml
- filename: untangle-bio-tea-api-openapi.yml
  format: yaml
  label: untangle.bio Tea API
  slug: untangle-bio-tea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-tea-api-openapi.yml
- filename: untangle-bio-unit-operations-api-openapi.yml
  format: yaml
  label: untangle.bio Unit Operations API
  slug: untangle-bio-unit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-unit-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: untangle.bio
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: run.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 20:19:30 2027 GMT
  host: untangle.bio
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:33:51 2027 GMT
  host: biotechdsp-579272663320.europe-west1.run.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: untangle.bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for untangle.bio, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: untangle.bio
provider_slug: untangle-bio
slug: untangle-bio-domain-security
source_filename: untangle-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: untangle.bio\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:19:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: biotechdsp-579272663320.europe-west1.run.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:33:51 2027 GMT\n  hsts: null\ndomains:\n- domain: untangle.bio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: run.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/untangle-bio/security/untangle-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
