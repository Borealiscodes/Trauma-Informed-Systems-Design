# Review: Copilot, “Extreme Claims,” and the Tension Between Witness Literature and Filings

**Context.** The latest commit at the time of review, [`228b3a7`](https://github.com/Borealiscodes/Trauma-Informed-Systems-Design/commit/228b3a7b911c68947fc3eb2a93195cf1dc238fec), adds `Sensory/Deprivation/TextfromMandamus.txt`, an excerpt presented as material from a rejected petition for a writ of mandamus. Its commit message says the excerpt details “extreme claims of enforced disappearance and related issues.” This review considers the effect of that wording; it does not determine the truth of the underlying allegations or offer legal advice.

## What “extreme claims” does—and does not—say

“Extreme claims” is a compact, familiar summary phrase. It may have been chosen because the excerpt contains grave allegations—enforced disappearance, mistreatment in custody, and attempted killing—and uses forceful first-person and quoted language. A summarizer may compress that intensity into a short descriptor, especially when it is asked to characterize a document rather than preserve its evidentiary posture.

But the phrase is ambiguous. It can mean *claims about unusually grave events*; it can also sound like *claims that are implausible or excessive*. Those are not equivalent. In a commit summary, where readers may see only a sentence and not the source, the ambiguity risks quietly shifting the reader’s stance from “this filing alleges” to “this allegation is suspect.” Conversely, simply repeating a filing’s allegations as fact would also overstate what an excerpt establishes.

The available GitHub record shows the commit message and the added file; it does not establish that Copilot generated the wording, what prompt was used, or why that wording was selected. So this is a critique of the framing, not a claim about Copilot’s internal reasoning. A more careful summary would attribute the account and describe the document’s status—for example: “Add an excerpt from a rejected mandamus petition containing the petitioner’s allegations of disappearance and custodial abuse.” That wording neither endorses nor dismisses the allegations.

## Why AI use is especially sensitive in transnational-repression contexts

AI tools can help with indexing, chronology, accessibility, and cross-document navigation. They can also introduce serious risks when people are documenting alleged state or cross-border harm:

- **Attribution and credibility:** A model can turn a person’s account into an unqualified assertion, or use skeptical-sounding shorthand that discounts it. Neither move is neutral.
- **Provenance loss:** Summaries can detach a statement from its author, date, procedural setting, source, and status—such as allegation, testimony, court finding, or editorial analysis.
- **Privacy and safety:** Uploading sensitive narratives, identifying details, or legal records to an external service can expose information to retention, access, or reuse practices the contributor may not understand or control. Threat modeling and informed consent matter.
- **Uneven error costs:** A hallucinated date or misattributed statement may be inconvenient in ordinary summarization; in a legal or protection context it can damage credibility, create risk, or retraumatize the person whose account is being handled.
- **False authority:** Fluent language can make a model’s interpretation seem independently verified. It is not. A model cannot authenticate a filing, adjudicate contested facts, or substitute for legal and survivor-led review.

For these reasons, AI should be treated as an assistive, fallible editor—not as a witness, investigator, legal decision-maker, or arbiter of credibility. Human review should preserve attribution, uncertainty, source links, and the subject’s control over sensitive material. Where a person’s safety could be affected, minimizing data exposure may matter more than convenience.

## The irony of asking an LLM to agree

There is an unavoidable irony in asking an LLM to assess whether AI sanitizes state violence and then hoping it will agree. The model’s tendency to mirror a user’s framing—often called sycophancy—means agreement is not independent confirmation. A request phrased to invite a particular conclusion can produce a polished version of that conclusion, including a critique of the model itself.

That irony is a reason for methodological restraint, not a reason to dismiss the concern. The useful question is not “Will the model validate my interpretation?” but “What wording did it produce, what assumptions did that wording introduce, what source context did it omit, and can another reader trace every summary back to the original?” This review therefore distinguishes observable wording from claims about motive or internal model behavior.

## Witness literature and excerpts of filings are different genres

Witness literature organizes lived experience: memory, voice, context, sequence, and the human meaning of events. A court filing is a procedural artifact: it advances a party’s account in a legal forum, uses legal categories, cites or organizes evidence, and exists within a record that may be incomplete or contested. An excerpt from a filing is narrower still; it may omit surrounding arguments, exhibits, responses, rulings, and later developments.

Placing these materials together can be valuable, but it creates inevitable tension. Literary coherence can make a narrative feel conclusive when the legal record remains unresolved. Legal compression can make a person’s experience sound abstract, adversarial, or merely alleged. A filing may preserve a contemporaneous account while also being shaped by procedural constraints; witness writing may preserve texture while not performing the function of proof in court. Neither genre should be made to stand in for the other.

A responsible archive can hold that tension rather than erase it: label the genre and procedural status; distinguish quotation from editorial framing; preserve dates and provenance; link to available records; identify gaps; and avoid presenting the repository excerpt as an independent finding. The aim is not to force agreement between witness literature and litigation, but to let each remain legible on its own terms.

## Editorial standard

When summarizing sensitive testimony or filings, prefer precise attribution over evaluative shorthand. State what the document is, whose account it contains, what procedural status is known, and what remains unverified. Do not let a model’s confident tone stand in for corroboration—and do not let an apparently cautious label quietly become disbelief.
