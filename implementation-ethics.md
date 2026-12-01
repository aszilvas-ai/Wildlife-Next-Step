# Wildlife Next Step: Implementation and Ethics Reflection

## Product judgment

I chose this problem because people who encounter a wild animal may want to help but not know whether to intervene or whom to call. My own experience trying to find a rehabilitator for a young raccoon showed me how difficult it can be to locate an organization that accepts a particular animal, especially on weekends or after-hours. That experience made me interested in bringing guidance and directory information together in one place.

I initially thought of the product as a way to move quickly from an encounter to a recommendation. Building and evaluating the prototype helped me see that speed is not the only goal. People may have incomplete information, and a recommendation can be misleading if the tool treats uncertainty as a definite answer. I therefore prioritized a complete fictional practice flow, clear reasons for results, opportunities to review answers, and a way to continue without guessing. The prototype is not a real wildlife reporting or animal-care service.

The intended AI role is to help organize a person's description and identify relevant follow-up questions. A user might not know the right terms for what they have observed, so a future AI system could help translate their description into information that can be reviewed. The submitted prototype does not do that with live AI. It uses preset questions, programmed rules, and prepared responses to demonstrate the experience. 

## Building with AI and human judgment

I used ChatGPT and the Replit Agent to help plan changes, develop and test the prototype, and organize documentation. AI assistance helped me turn peer comments into specific requests, such as grouping questions onto fewer screens and moving after-hours guidance above provider listings. It also made it easier to try revisions without building every part from scratch.

I used my judgement when advising the AI. During my original problem framing, ChatGPT suggested that AI could make the final decision about wildlife care. I revised that idea because a model could misunderstand the situation or produce unsafe advice. Instead, I proposed that AI help organize the user's account and ask follow-up questions, while expert-reviewed information and rules guide any suggested path. That expert review is still a future step whereas the current prototype uses programmed rules and has not been validated by a rehabilitator.

Another example was the “More information needed” result. An earlier AI-produced version let a user leave the injury answer unknown, but I realized that this could still feel like a dead end if the person could not tell whether the animal was injured. I asked for a further revision that explains that the user can remain unsure, stay at a safe distance, and find wildlife resources. The change was important because asking for more information should not encourage someone to approach an animal or guess. I needed to make it clear that these are wild animals, and people should not endanger themselves to create a solution to the problem. 


## Risks and trade-offs

**Course concept 1: Over-reliance on AI (automation bias)**

One course concept relevant to my project is over-reliance on AI, sometimes called automation bias: the tendency to trust a system's output more than the evidence supports, especially when the user is stressed or unsure. A person may treat a suggested next step as a diagnosis or assume the tool has enough information when it does not. An inaccurate answer could cause someone to intervene unnecessarily or delay seeking qualified help. Wildlife and the person trying to help could both be affected. Rehabilitators could also receive unnecessary contacts if users rush or guess in order to see a result.

The prototype responds by letting users choose "Not sure," review and edit answers, and see why important unknowns prevent a specific route. It provides guidance and links to sources rather than requiring a guess. In a test, selecting "Not sure" for injury produced a "More information needed" result and a section for someone who still could not tell. Another test showed that changing an injury answer to visible bleeding changed the result. These tests show that the controls worked for those examples; they do not show that users will always give accurate information or that every recommendation is appropriate. Thinking about over-reliance is why I designed the tool to show its reasoning and admit uncertainty instead of always producing a confident answer.

**Course concept 2: Privacy and data minimization**

A second course concept is privacy, specifically data minimization: collecting only the information a product actually needs for its purpose. A real wildlife encounter could reveal someone's location and contact information. Collecting an exact address, photograph, or callback number without a clear reason could expose information about the person or place. The classroom prototype asks for fictional details and does not send or save answers as a report. The directory flow uses a county rather than requiring an exact location. This limits collection in the current experience, but a future product that sends messages or stores reports would need clear consent, a reason for each field, limited access, and a retention policy. Those future protections are not yet implemented. Applying data minimization is why I chose county-level matching instead of asking for a precise location.

There is a trade-off between helping someone reach a professional and avoiding unnecessary contacts. Unknown information should not be treated as proof of an injury, but uncertainty can still leave a person concerned and needing help. The prototype gives access to official resources while acknowledging that a directory listing does not guarantee availability. I cannot yet claim that this design reduces rehabilitators' workload or that the resource snapshot remains current. A rehabilitator should review both the guidance and how the tool might affect their work.

## Evidence, limitations, and entrepreneurial learning

The fictional examples showed distinct practice routes for a normally moving squirrel and a squirrel with visible bleeding. Peer feedback revealed both strengths and problems: the explanation and checklists helped users understand a result, but the “Not sure” path created a dead end, and the urgent steps were difficult to find. The revisions addressed those observations by supporting uncertainty, grouping questions into five screens, and moving urgent guidance above listings. These cases provide early evidence about the experience, but not proof of reliability across real wildlife situations.

My biggest lesson is that a useful AI product is not just a model that produces an answer. It is also the questions it asks, what it does when it does not know, the user's ability to correct it, and the people who may be affected by its output. In a future venture or my ESTEEM capstone, I would use the same approach: identify the people affected beyond the immediate user, test a small central task, invite domain experts to challenge assumptions, and separate what the evidence shows from what still needs validation.

My next priority is to ask a permitted wildlife rehabilitator whether the flow, proposed guidance, and contact process would be useful or create unnecessary work. I would also test more combinations of answers and establish how directory information would be kept current. Until then, the prototype remains a classroom exercise with programmed behavior.




