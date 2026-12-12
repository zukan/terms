Established: March 6, 2025  
Last revised: December 12, 2026

zukan.com, Inc. ("we") provides AI Coloring (the "Service"). This policy explains the information we collect and use. Words and pictures used to make coloring pages or videos may be sent through our servers to AI services operated by other companies.

## 1. Information and purposes

Depending on the features you use, we collect and store:

- Account information such as your account ID and display name when you sign in
- Words you type, words for pictures you select, and words describing a Type Diagnosis result
- Your selected age group, language and region settings
- Generated coloring pages, pictures submitted for videos, and generated videos
- At an event venue iPad operated by staff, the pose you select and the positions of body joints read on the device from the camera image (the joint position values are sent to our server; camera images and photos are not sent)
- Video credits and account history, including free event participation credits
- Service usage and processing records

We use this information to create and display coloring pages and videos, run automatic content checks, answer inquiries, respond to misuse, and improve the Service. Analysis for improvement may use information processed so that it does not identify individuals. This does not guarantee a particular legal anonymization standard or describe an AI provider's training settings.

For a zukan account, you enter a phone number and SMS code on a browser sign-in page. The phone number is not an input for making a coloring page. The account service has separate conditions for registration and use.

## 2. Information sent to AI services

Available AI features may send the following through our servers:

- Words for a coloring page and a longer picture description generated from them
- The selected age group, converted to a representative age, and language and region settings
- Generated pictures for automatic checking
- A picture used for a video and a description of its movement
- A description used to make an event venue coloring page, which may include a description of the posture that our server writes from the selected pose and the body joint positions, sent to the AI that makes the line art

We do not send your name or phone number to the AI companies. We do not send the account ID itself either, but when making a video, we may attach a separate identifier derived from your account ID and other values to the request so that the same processing is not repeated. Matched against our records, this identifier shows which account made the request. For personal information contained in the words or pictures themselves, see the paragraph later in this section.

There are processing paths using the OpenAI API and Microsoft Azure OpenAI Service for descriptions, image generation or editing, generated-image checks, and matching words to pictures. The path depends on the feature and server configuration. Some paths use Microsoft's service rather than OpenAI's own API.

For videos, the source picture is sent to Gemini on Google Cloud Vertex AI to generate a movement description. The same picture is also sent to Veo through a gateway to generate the video. We may store the submitted picture and generated video on our servers linked to the account. For an event work, an already stored colored picture may be retrieved. This explanation does not promise that every app version or library work supports video creation.

For generating coloring page descriptions, there are also processing paths using Anthropic's Claude API through our inference service. In these paths we send the words you entered, the representative age converted from the age group, and language and region settings, and we do not send pictures. If the processing or handling changes, we will update this policy or the information in the relevant screen.

Our servers include processing that stores content linked to an account. Words and pictures sent to AI services may themselves contain personal information. Please help your child avoid typing or drawing names, addresses, faces or other personal details.

To match a word to a picture, the app sends the word to our matching service at ai.zukan.com. Matching requests do not include an account-authentication header; this does not establish that the words are anonymous. A configuration can send a word to Microsoft Azure OpenAI Service when no cached match is available, and the word may be logged or stored. When built-in picture words are matched before the AI creation consent screen, transmission to our server, and transmission to the AI service when no cached match exists, can also occur. The Android version and iOS versions earlier than 3.0 do not have this in-app consent procedure.

## 3. Consent and withdrawal

Where the app requests consent for AI features, read the explanation on that screen and make your choice. You can withdraw your consent at any time from "Withdraw consent" on the Account screen. After you withdraw, the app does not use AI to start new coloring pages or videos until you consent again. Creation requested before you withdrew may continue to be processed on our servers after you withdraw and may be completed. Your consent is stored on this device. The Android version and iOS versions earlier than 3.0 have neither this in-app consent screen nor the option to withdraw consent (Section 2). Staff-operated event iPads do not use this in-app procedure. On those iPads, consent may instead be obtained separately, for example through posted notices at the venue.

A simple question intended for grown-ups does not guarantee verification of age or parental identity. Withdrawing consent does not automatically retrieve or erase information already sent. Contact the office below about deletion.

## 4. AI providers and where processing happens

The following summarizes providers' published standard practices, checked on October 20, 2026. Features and legal exceptions differ; this policy does not guarantee that every submission is excluded from storage, training or human review.

- **OpenAI API:** inputs and outputs are not used for model training or improvement unless the customer explicitly permits sharing. Abuse-monitoring logs normally last up to 30 days, with legal and safety exceptions. API features may store other application data. Image and file inputs undergo safety checks; suspected child sexual abuse material may be retained for human review. This image-retention exception can apply even under special retention controls. [Provider documentation](https://developers.openai.com/api/docs/guides/your-data)
- **Microsoft Azure OpenAI Service:** inputs and outputs are not provided to OpenAI. They are not used for foundation-model training or product and service improvement without permission or instruction. Suspected misuse may be reviewed automatically or by authorized people. Processing location depends on deployment type. Global deployments may process where the model is offered; DataZone deployments may process within the specified data zone. [Provider documentation](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)
- **Google Cloud Vertex AI:** customer data is not used to train or fine-tune models without prior permission or instruction. Inputs may be logged for abuse monitoring; zero retention has feature-specific conditions and settings. [Provider documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance)
- **Anthropic API:** commercial API data is not used for training by default, with feedback and permission exceptions. Ordinary input/output retention is within 30 days, with longer retention possible for policy violations, safety, legal, feature or contractual reasons. This does not claim special retention terms for our account. [Training documentation](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training) and [retention documentation](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)

These services may process information in several countries, including the United States. Because the providers process in facilities in several countries, we cannot identify every country in advance. A service brand is not necessarily the legal entity that contracts with us. Contact the office below for details about processing destinations. The [Japanese Personal Information Protection Commission's foreign-system resources](https://www.ppc.go.jp/personalinfo/legal/kaiseihogohou/#gaikoku) provide reference information.

## 5. Third-party provision and outsourcing

We use external services, including AI and server operators, for the purposes above. Our policy is to obtain consent and provide information where required by applicable law for third-party or overseas transfers of personal data. Provision may also occur where permitted by law, such as a legal requirement. This policy does not determine that every AI operation is legally an outsourcing arrangement.

Our policy is to select and supervise processors as appropriate to the information involved. The AI providers' public practices are linked above. We do not guarantee that we have individually agreed identical terms to this policy with every provider, or that providers can never use data for another purpose.

## 6. Other external services and older versions

We use services such as Apple App Store, Google Firebase for zukan account SMS sign-in, and Google Forms for account deletion requests. Browser sign-in pages and forms also have their providers' data practices.

Android versions, and iOS versions earlier than 3.0, may use Google Play Services, Google Analytics and third-party error collection. Information may include device and OS details, usage times and IP addresses. Older versions also have a path that requests an avatar from DiceBear (api.dicebear.com) using an account ID. Use of these external services and avatar handling differ between app versions. Records may also remain on our servers and in your browser.

## 7. Children

Children should use the Service with a parent or guardian. In iOS version 3.0 and later, except in the following two cases, the app asks for a parent or guardian's consent before AI is used to make coloring pages or videos. Words for built-in pictures may be matched before consent (Section 2). Event venue iPads operated by staff do not use this consent procedure (Section 3). The Android version and iOS versions earlier than 3.0 do not have this in-app consent procedure (Section 2). An app age rating does not change the shared account service's registration conditions or establish verified parental identity. Please supervise children to avoid entering or drawing personal information. Contact the office below about children's information or deletion requests.

## 8. Storage and account deletion

Words, coloring pages, pictures submitted for videos, videos and usage history may remain on our servers. An account deletion request or account closure does not necessarily delete all of these automatically. We do not promise a uniform deletion scope or completion time.

There is a mechanism for requesting account deletion through a Google Form opened in the browser from an Account-screen item such as Request Account Deletion. Your account ID is prefilled, and Google Forms collects your submitted answers. You may also contact the office below about deletion.

Receipt of a deletion request does not mean that the account or related content has been deleted.

Pictures saved to your device and data shared to other apps are not deleted solely by operations on our servers. Unlinked matching words, logs and data retained by AI providers may not be individually retrievable and deletable per user.

This policy does not specify a confirmed common deletion deadline for all server content. Processing logs may contain words. Log retention depends on operational settings and law; we do not guarantee that all logs disappear after 30 days. See section 4 for AI providers' published standard retention practices.

## 9. Logs and cookies

Our servers may record requests and processing, including entered words. Section 6 describes differences in third-party services between app versions.

Servers may set technical cookies for purposes such as connection routing. Browser sign-in pages and forms may use their own cookies. Restricting cookies through device or browser settings may make some features unavailable.

## 10. Security

Our security objective is to prevent leakage or loss of personal information. We cannot guarantee absolute security for internet transmission or electronic storage.

We use encrypted communication (HTTPS) and account authentication, and we check that only the owner can retrieve pictures and videos.

## 11. External sites

Please also read the privacy policy of any external site opened from the Service.

## 12. AI-generated content

Even where automatic checks or provider safety filters are used, inappropriate, inaccurate or unexpected content may be generated. Not every problem can be prevented. Please report problems to info@zukan.com.

## 13. Information requests and company details

For requests for disclosure, correction, addition, deletion, stopping use or other handling of your personal information, and for service inquiries, contact info@zukan.com. After confirming your identity, we will respond without delay in accordance with applicable law. If we cannot grant a request, we will explain that and the reason. We will explain any identity-confirmation information needed for your particular request.

Operator: zukan.com, Inc.  
Location: 8F US Building, 1-6-15 Hirakawacho, Chiyoda-ku, Tokyo 102-0093, Japan  
Representative: Junichiro Yamade, Representative Director  
Contact: info@zukan.com

## 14. Changes

An updated policy applies when it is published on this page. The date established and the date last revised are shown at the top of this page.

Publication alone does not replace any separate notice, consent or other procedure required for a change.

This policy is written in Japanese, and the English text is a translation for reference. If the two differ, the Japanese text prevails.
