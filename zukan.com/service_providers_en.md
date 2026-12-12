# Zukan.com, Inc.: List of outside businesses

Updated: December 12, 2026

This is a list of the outside businesses that our services use to handle information. Our services' privacy policies refer to it. For each business, it shows which services use it and for what, and for AI services, it also shows the countries where they process information and how each company says it handles data. The Japanese version of this list prevails if the two differ.

The company names listed here may differ from the legal entities we contract with. The summaries of how each company handles data are our summaries of each company's public materials (checked October 20, 2026), and those materials also describe exceptions. The businesses listed here may process information in several countries, including the United States, and we cannot identify every country in advance.

## AI services

Depending on the feature and settings, our servers send information to the AI services of the following companies. Not every company receives the same information.

### OpenAI

- Services and uses:
  - AI Coloring: writing coloring page descriptions, generating and editing line art (AI-written picture descriptions, event venue posture descriptions and pictures to be edited are sent), and checking generated pictures
- Countries where data is processed: the United States and other countries
- Data handling the company describes: inputs and outputs are not used to train models unless we permit sharing. Abuse monitoring logs are usually kept for up to 30 days and may be kept longer for legal or safety reasons. Images sent are checked for safety, and images suspected of child sexual abuse may be kept for human review. ([public materials](https://developers.openai.com/api/docs/guides/your-data))

### Microsoft

- Services and uses:
  - AI Coloring: writing coloring page descriptions, generating and editing line art (AI-written picture descriptions, event venue posture descriptions and pictures to be edited are sent), checking generated pictures, and matching words to built-in pictures
- Countries where data is processed: the United States and other countries. The processing region depends on the deployment type.
- Data handling the company describes: Microsoft does not pass inputs and outputs to OpenAI and does not use them to train foundation models or improve products without our permission. Content suspected of abuse may be reviewed by automated systems or by authorized Microsoft staff. ([public materials](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy))

### Google

- Services and uses:
  - AI Coloring: writing video movement descriptions and making videos
- Countries where data is processed: the United States and other countries
- Data handling the company describes: data is not used to train or tune models without prior permission. Inputs may be logged for abuse monitoring, and settings that avoid logging have conditions that depend on the feature. ([public materials](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance))

### Anthropic

- Services and uses:
  - AI Coloring: writing coloring page descriptions (only words, the age number and language and region settings are sent; pictures are not)
- Countries where data is processed: the United States and other countries
- Data handling the company describes: for the commercial API, inputs and outputs are not used for training by default. Inputs and outputs are usually deleted within 30 days and may be kept longer for reasons such as usage policy violations or legal requirements. ([training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training), [retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data))

## Other external services

- Google Cloud: running our servers and storing data (processed mainly in Japan)
- Google Firebase: SMS sign-in for zukan accounts (shared by the services that use zukan accounts, such as AI Coloring, Uo Mikke and FishDays)
- Apple App Store: distribution of the AI Coloring app
- Google Forms: AI Coloring account deletion requests (the account ID is filled in in advance)
- The AI Coloring Android version and iOS versions earlier than 3.0 may use Google Play Services and Google Analytics (Firebase). They may also send the account ID to DiceBear (api.dicebear.com) to fetch avatars.

These businesses may also process information abroad, including in the United States. Login pages and forms opened in a browser are also subject to that service's privacy policy.
