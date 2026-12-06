### Field notes from a day with FaceOnLive

I build onboarding flows, and most of my week comes down to one question: is the person at the keyboard the person on the ID?

FaceOnLive is what I use to answer it. A user sends a selfie and a photo of a document. The service reads the document, checks that the selfie is a live person, and compares the face to the portrait on the card. Sanctions and PEP screening runs in the same flow, so I don't have to bolt on a second vendor.

**What I lean on**

- Passports, national IDs, driver licences and residence permits through the same API
- Liveness that turns away a photo of a photo and a screen replay
- Web and mobile SDKs, so capture happens inside our own app

**What still needs a person**

- Very old documents
- Glare, cropped edges and poor lighting
- Identical twins

Those cases go to manual review. I treat that queue as part of the design, not as a failure of it.

I keep these notes for myself, and for whoever inherits the integration after me.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=hwari09)