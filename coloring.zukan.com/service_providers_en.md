# AI Coloring: AI services and other external services

Updated: December 12, 2026

This is the list referred to in Sections 2 and 4 of the [AI Coloring Privacy Policy](https://zukan.github.io/terms/coloring.zukan.com/privacy_policy_en.md). The Japanese version of this list prevails if the two differ.

## AI services

Depending on the feature and settings, our servers send information to the AI services of the following providers. Not every provider receives the same information. The summaries of how each provider handles data are our summaries of each provider's public materials (checked October 20, 2026), and those materials also describe exceptions. The company names listed here may differ from the legal entities we contract with.

### OpenAI

- Used for: writing coloring page descriptions, generating and editing line art (including for event venues), and checking generated pictures
- Countries where data is processed: the United States and other countries
- Data handling the provider describes: inputs and outputs are not used to train models unless the customer opts in to sharing. Abuse monitoring logs are usually kept for up to 30 days and may be kept longer for legal or safety reasons. Images sent are checked for safety, and images suspected of child sexual abuse may be kept for human review. ([public materials](https://developers.openai.com/api/docs/guides/your-data))

### Microsoft

- Used for: writing coloring page descriptions, generating and editing line art (including for event venues), checking generated pictures, and matching words to built-in pictures
- Countries where data is processed: the United States and other countries. The processing region depends on the deployment type.
- Data handling the provider describes: inputs and outputs are not provided to OpenAI and are not used to train foundation models or improve products without permission. Content suspected of abuse may be reviewed by automated systems or by authorized Microsoft staff. ([public materials](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy))

### Google

- Used for: writing video movement descriptions and making videos
- Countries where data is processed: the United States and other countries
- Data handling the provider describes: data is not used to train or tune models without prior permission. Inputs may be logged for abuse monitoring, and settings that avoid logging have conditions that depend on the feature. ([public materials](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance))

### Anthropic

- Used for: writing coloring page descriptions (only words, the age number and language and region settings are sent; pictures are not)
- Countries where data is processed: the United States and other countries
- Data handling the provider describes: for the commercial API, inputs and outputs are not used for training by default. Inputs and outputs are usually deleted within 30 days and may be kept longer for reasons such as usage policy violations or legal requirements. ([training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training), [retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data))

## Other external services

- Apple App Store: app distribution
- Google Firebase: SMS sign-in for zukan accounts
- Google Forms: account deletion requests (the account ID is filled in in advance)

The Android version and iOS versions earlier than 3.0 may use Google Play Services, Google Analytics, third-party error reporting services, and DiceBear (api.dicebear.com) for fetching avatars.

These services may also process information abroad, including in the United States. Login pages and forms opened in a browser are also subject to that service's privacy policy.
