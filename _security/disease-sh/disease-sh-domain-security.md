---
api_specs:
- filename: disease-sh-covid-19-apple-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: Apple API'
  slug: disease-sh-covid-19-apple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-apple-api-openapi.yml
- filename: disease-sh-covid-19-government-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: Government API'
  slug: disease-sh-covid-19-government-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-government-api-openapi.yml
- filename: disease-sh-covid-19-jhucsse-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: JHUCSSE API'
  slug: disease-sh-covid-19-jhucsse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-jhucsse-api-openapi.yml
- filename: disease-sh-covid-19-nyt-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: NYT API'
  slug: disease-sh-covid-19-nyt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-nyt-api-openapi.yml
- filename: disease-sh-covid-19-therapeutics-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: Therapeutics API'
  slug: disease-sh-covid-19-therapeutics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-therapeutics-api-openapi.yml
- filename: disease-sh-covid-19-vaccine-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: Vaccine API'
  slug: disease-sh-covid-19-vaccine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-vaccine-api-openapi.yml
- filename: disease-sh-covid-19-variants-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: Variants API'
  slug: disease-sh-covid-19-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-variants-api-openapi.yml
- filename: disease-sh-covid-19-worldometers-api-openapi.yml
  format: yaml
  label: 'disease.sh COVID-19: Worldometers API'
  slug: disease-sh-covid-19-worldometers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-covid-19-worldometers-api-openapi.yml
- filename: disease-sh-influenza-cdc-api-openapi.yml
  format: yaml
  label: 'disease.sh Influenza: CDC API'
  slug: disease-sh-influenza-cdc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disease-sh/openapi/disease-sh-influenza-cdc-api-openapi.yml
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
  dnssec_validated: true
  domain: disease.sh
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 14:17:46 2027 GMT
  host: disease.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: disease.sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for disease.sh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: disease.sh
provider_slug: disease-sh
slug: disease-sh-domain-security
source_filename: disease-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: disease.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:17:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: disease.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disease-sh/security/disease-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- COVID-19
- Disease
- Health
- Epidemiology
- Influenza
- Vaccines
- Open Data
- Public Health
- Public APIs
---
