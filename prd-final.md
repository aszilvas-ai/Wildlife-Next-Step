# Wildlife Next Step: Final Product Requirements Document
## Problem and primary user

People who find a wild animal often want to help but may not know whether intervention is needed or whom to contact. Finding a rehabilitator who works with a particular animal can require searching through directories, especially outside normal hours. Unnecessary intervention may affect the animal and use limited rehabilitation resources, while delayed help can also have consequences. For this specific prototype, I am focused on people who find animals in Indiana.
A 2024 YouGov survey reported by IFAW illustrates this gap. More than 80% of Australian adults surveyed were willing to help injured wildlife, but only about half knew whom to contact. Wanting to help and knowing how to help are not always the same. (Source: [IFAW, "Most Aussies willing to help injured wildlife, but half don't know how"](https://www.ifaw.org/au/press-releases/most-aussies-willing-help-injured-wildlife-half-dont-know-how))


The intended user is a member of the public who encounters a wild animal and needs a clearer next step, possibly outside a rehabilitator’s normal hours. They may not know the animal’s species, have little experience with wildlife, and feel an urgent desire to help. Wildlife Next Step is intended to make information easier to navigate and help users understand their options. It is a guide to wildlife professionals and official resources, not a replacement for them.
The idea for Wildlife Next Step came partly from my experience finding a young raccoon and trying to locate an Ohio rehabilitator who would accept it. It was evening, and finding animal-specific contact information and reaching someone took substantial searching. The [Ohio Division of Wildlife's rehabilitator directory](https://dam.assets.ohio.gov/image/upload/ohiodnr.gov/documents/wildlife/permits/Ohio%20DOW%20Wildlife%20Rehabilitators.pdf) shows why finding a match can require extra work. Many rehabilitators do not accept raccoons, including some because of restrictions related to the raccoon rabies strain barrier zone. This experience made me want to create a clearer way for people to find relevant wildlife resources.

## Central user journey
1. The user opens a built-in fictional example or starts a scenario of their own.

2. The user answers a series of questions about the fictional encounter. They select the time of day and the type of animal, then describe its size and appearance and whether a parent or adult animal was seen nearby. They answer whether an injury or other urgent concern is visible, whether the animal is moving normally, whether there is immediate danger nearby, and whether weakness, coldness, or distress is reported. Finally, they select any actions already taken, such as observing from a distance or keeping people and pets away. Users should answer based on what is already known rather than approaching the animal to check. If they do not know an answer, they can select “Not sure” and continue without guessing.
3. The user reviews the answers and can edit them before viewing a result.
4. Depending on the answers, the prototype shows one of several results and explains why it was selected. If no injury or other concern is reported, it may suggest leaving the animal alone and observing from a distance. If an injury, movement problem, or another concern is reported, it may suggest contacting a permitted wildlife rehabilitator and show safety notes and relevant contact information. For an urgent situation, it also displays after-hours guidance and links to resources. If important information remains unknown, it shows “More information needed” instead of guessing and offers guidance for someone who still cannot tell. 
5. If the result suggests professional guidance, an Indiana wildlife rehabilitator directory appears. The user can select a county and review listings whose published animal coverage includes the selected animal. Each listing provides contact information and any available notes about the animals the rehabilitator accepts.
The prototype encourages the user to check the listing and contact the rehabilitator before making plans. If the situation is urgent or occurs after hours, it also displays guidance for finding another appropriate contact or resource. The directory information comes from an Indiana DNR snapshot, so users should check the current official directory. A listing does not confirm that a rehabilitator is available, will respond, or can accept the animal.


## Features and Status at the Checkpoint

| Feature | Status | Description |
| --- | --- | --- |
| Fictional examples and questions | Functional | Users can choose a built-in example or answer questions about a fictional wildlife situation. The questions cover details such as the animal’s type and appearance, whether a parent was seen, possible injuries, movement, nearby danger, and actions already taken. The nine questions are grouped into five screens. |
| Answer review and editing | Functional | Before seeing a result, users can review their answers and return to a question to change an answer. In one test, changing the injury answer from “No visible injury” to “Visible bleeding” updated the result while preserving the other answers. |
| “Not sure” and uncertainty guidance | Functional | Users can select “Not sure” instead of guessing. When the injury status is unknown, the result explains that more information is needed before the prototype can suggest a specific path. It also provides an “If you still can’t tell” section with guidance and links to wildlife resources. |
| Results and explanations | Functional using pre-programmed rules | The prototype uses the selected answers to display a practice result and explain why it was selected. Results may suggest observing from a distance, seeking professional guidance, or reviewing unknown information. A live AI model does not generate these results. |
| Indiana rehabilitator directory | Functional using programmed directory | When professional guidance is suggested, users can select an Indiana county and see directory listings whose published animal coverage includes the selected animal. The information comes from a snapshot of the Indiana DNR directory. The prototype does not verify current hours, availability, responses, or whether a rehabilitator can accept an animal. |
| Urgent and after-hours guidance | Functional | Relevant results display urgent after-hours steps and links to resources. The guidance is shown above the provider listings. The prototype does not determine whether waiting is safe or guarantee that help is available. |
| AI interpretation of a written description | Future | A future version could use AI to organize a user’s description, identify missing details, and ask follow-up questions. No live AI model is connected to the submitted prototype, and the current tests do not establish how accurately a model would perform this task. |
| Saved sessions | Future | The prototype does not save a user’s progress or past results. Saving a practice session could be considered in a future version, with attention to privacy. |
| Integration with rehabilitators | Future | The prototype does not send reports to rehabilitators or confirm their availability. Direct communication or an updated directory could be considered in the future. |

The current version uses a five-screen question flow. It presents fictional situations and does not save or send answers as a wildlife report. A listing or message draft is not confirmation that a rehabilitator is available.

## Intended AI role and user control

In a future version, AI could read a user's description of an encounter, organize the observations, identify important unknowns, and suggest follow-up questions in plain language. It would appear after the user describes what they found. Its inputs would be the user's description and responses, potentially including animal appearance, time, parent sightings, and actions already taken. Its output would be a short summary and possible follow-up questions for the user to review. The intended value is to make it easier to describe an unfamiliar situation without knowing the right terminology.

AI may be useful because people can describe the same situation in different ways. Fixed questions and templates are predictable, but they may not capture everything a person wants to explain. A directory search can help locate contacts, but it does not organize the details of an encounter. AI could help identify information that may matter, such as whether the animal is moving normally or whether a parent has been seen, and suggest follow-up questions. Expert-reviewed rules and sources would still be important for determining and checking any suggested next step.

The user should remain able to mark information unknown, review and correct answers, and consult original sources. The original framing proposed that AI should not diagnose animals or generate feeding, medication, or treatment advice, and that expert-reviewed guidance should constrain any future recommendations. Expert review is a future priority, not a completed validation. The current prototype does not interpret an open-ended description with a live model. Its examples and results demonstrate the intended experience through preset questions, rules, and prepared text.

## Implementation overview

The user interacts with a web interface that presents fictional examples, questions, a review screen, and results. Answers remain in the active session and are evaluated by programmed routing rules. The result uses prepared explanations and a snapshot of Indiana DNR rehabilitator directory information. Official resource links let a user check the sources. No live AI model or external AI API is connected to the submitted experience and no human manually generates responses during the flow.

## Evidence and product decisions

- A peer reported that selecting “Not sure” led to a request for a better answer and prevented them from continuing. The revised flow provides a clue, preserves uncertainty, and, for an unknown injury, displays “More information needed” with a safe way to seek guidance. The before-and-after check supports improvement to this interaction, not a claim of clinical accuracy.
- A peer found the question flow long. The simulation was shortened. The nine questions were grouped into five screens while preserving the individual questions. This reduces screens, but further user testing is needed to know whether it feels easier.
- A peer found urgent after-hours information below contact details and thought they should be seen earlier. It was moved ahead of the provider listings. 
- In a test, changing a fictional injury answer from no visible injury to visible bleeding preserved the other answers and changed the result to professional guidance. This demonstrates user control for that scenario.

The [checkpoint feedback table](README.md#response-to-peer-feedback), [five-case evaluation](README.md#evaluation-of-the-revised-prototype), and [before-and-after comparison](README.md#before-and-after) are in the [project README](README.md). The tests are early evidence about the prototype experience and scripted outputs, but they are not proof of readiness for real-world use. Speaking with actual wildlife rehabilitators would give a better sense of how helpful this prototype is.

## Limitations and priorities

The prototype currently supports practice, not real reports. It has no live AI, no verified real-time provider availability, and no saved progress. The directory snapshot can become outdated, and the prototype cannot assess an animal or guarantee that waiting is safe. 

The most valuable next step would be to ask a permitted wildlife rehabilitator to review the questions, guidance, and possible impact on their workload. Further priorities are to test more combinations with intended users and establish a reliable process for checking directory information before considering real-world use.

My original framing envisioned features such as optional photos, AI interpretation of written descriptions, and expert-reviewed after-hours guidance that all could be visited in future modifications. The first version does not integrate with every rehabilitator, and it does not save progress, photos, or exact wildlife locations. 
