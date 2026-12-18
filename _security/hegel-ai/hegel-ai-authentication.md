---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hegel AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hegel AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hegel AI
provider_slug: hegel-ai
scheme_count: 1
schemes:
- description: '"Before starting your app, you''ll need to have your `HEGELAI_API_KEY` set." Keys were issued by signing up at app.hegel-ai.com.'
  in: environment-variable
  name: HEGELAI_API_KEY
  type: apiKey
slug: hegel-ai-authentication
source_filename: hegel-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://raw.githubusercontent.com/hegelai/hegeljs/main/README.md\ndocs: https://github.com/hegelai/hegeljs\nname: Hegel AI authentication\nnote: There is no OpenAPI. The only documented credential is a Hegel AI API key for the (now unreachable) hosted platform, supplied to the hegeljs client through an environment variable. The self-hosted PromptTools library uses the underlying model providers' own keys (e.g. OPENAI_API_KEY).\nschemes:\n- type: apiKey\n  name: HEGELAI_API_KEY\n  in: environment-variable\n  description: '\"Before starting your app, you''ll need to have your `HEGELAI_API_KEY` set.\" Keys were issued by signing up at app.hegel-ai.com.'\n"
source_yaml_url: https://artifacts.apis.io/hegel-ai/authentication/hegel-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Prompt Engineering
- LLM Evaluation
- Open Source
- Developer Tools
- Vector Databases
---
