---
api_specs:
- filename: instabids-ai-drafts-api-openapi.yml
  format: yaml
  label: InstaBids Drafts API
  slug: instabids-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabids-ai/openapi/instabids-ai-drafts-api-openapi.yml
- filename: instabids-ai-jobs-api-openapi.yml
  format: yaml
  label: InstaBids Jobs API
  slug: instabids-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabids-ai/openapi/instabids-ai-jobs-api-openapi.yml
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
  domain: instabids.ai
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
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 10:52:49 2027 GMT
  host: instabids.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: instabids-app-git-ib-bigbang-justins-projects-e2daa9e4.vercel.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: InstaBids Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InstaBids, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: InstaBids
provider_slug: instabids-ai
slug: instabids-ai-domain-security
source_filename: instabids-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instabids.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:52:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: instabids-app-git-ib-bigbang-justins-projects-e2daa9e4.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: instabids.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n\
  \  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instabids-ai/security/instabids-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Homeowners
- Contractors
- Artificial Intelligence
- Bidding
- Construction
---
