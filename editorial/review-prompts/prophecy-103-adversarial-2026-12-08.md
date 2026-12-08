# Adversarial review prompt v2

Use this with a model different from the drafting model. Save the exact populated
prompt and raw response; record provider/model identity and date.

> Act as a rigorous but fair adversarial editor. Review this argument about an alleged
> Old Testament prophecy fulfilled by Jesus. Assume neither that Christian fulfilment
> claims are true nor that they must be naturalistically false.
>
> Identify: (1) any straw man; (2) logical gaps or overstatement; (3) omitted material
> evidence or strong counterarguments; (4) confusion among original meaning, reception
> and typology; (5) textual, translation, chronology or citation errors; and (6) unfair
> or inflammatory wording. State the strongest rebuttal to the proposed verdict. For
> each objection, say whether it could materially change the verdict and what evidence
> would resolve it. Do not invent citations or rewrite the article.
>
> Work only from the review packet below. Do not browse, open repository files, or
> use tools. If evidence needed for a judgment is absent, identify the omission
> rather than searching for it. This boundary is part of the review design: it makes
> resource use measurable and prevents unrelated corpus material influencing the
> review.
>
> ## Canonical claim and cited text

Seed-list wording: Enemies try to entangle Him by craft
OT reference: Psalms 38:12
Ps.38.12: Those who seek my life lay snares; those who wish me harm speak destruction, plotting deceit all day long.
NT reference: Mark 14:1
Mark.14.1: Now the Passover and the Feast of Unleavened Bread were two days away, and the chief priests and scribes were looking for a covert way to arrest Jesus and kill Him.
  Note: Literally and the Unleavened; see Exodus 12:14–20.
NT reference: Matthew 22:15
Matt.22.15: Then the Pharisees went out and conspired to trap Jesus in His words.

## Additional context selected by the drafting editor

Ps.38.3: There is no soundness in my body because of Your anger; there is no rest in my bones because of my sin.
Ps.38.4: For my iniquities have overwhelmed me; they are a burden too heavy to bear.
Ps.38.11: My beloved and friends shun my disease, and my kinsmen stand at a distance.
Ps.38.12: Those who seek my life lay snares; those who wish me harm speak destruction, plotting deceit all day long.
Ps.38.13: But like a deaf man, I do not hear; and like a mute man, I do not open my mouth.
Ps.38.14: I am like a man who cannot hear, whose mouth offers no reply.
Ps.38.15: I wait for You, O LORD; You will answer, O Lord my God.
Ps.38.18: Yes, I confess my iniquity; I am troubled by my sin.
Ps.38.20: Those who repay my good with evil attack me for pursuing the good.
Mark.14.2: “ But not during the feast,” they said, “or there may be a riot among the people.”
Matt.22.16: They sent their disciples to Him along with the Herodians. “Teacher,” they said, “we know that You are honest and that You teach the way of God in accordance with the truth. You seek favor from no one, because You pay no attention to external appearance.
Matt.22.17: So tell us what You think: Is it lawful to pay taxes to Caesar or not?”
Matt.22.18: But Jesus knew their evil intent and said, “You hypocrites, why are you testing Me?

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 38:12 is connected with the covert plan to kill Jesus in Mark 14:1 and the attempt to trap him in his words in Matthew 22:15.",
      "scope_notes" : "Keep the murderous arrest plot and the tax-question trap distinct. Neither Gospel verse explicitly names Psalm 38.",
      "type" : "later_christian_typology"
   },
   "claim_id" : "prophecy-103",
   "context" : {
      "shared_context_id" : "psalms-35-38",
      "summary" : "Psalm 38:12 describes enemies setting snares and plotting the afflicted speaker’s ruin. Mark 14:1 concerns a covert arrest and killing; Matthew 22:15 introduces the question about paying tax to Caesar."
   },
   "critical_case" : {
      "reasoning" : [
         "A shared motif is not sufficient evidence of an exclusive forecast.",
         "The Gospel references should not be collapsed into one conspiracy scene.",
         "Absence of citation leaves deliberate authorial allusion unestablished; it does not rule out a later theological comparison."
      ],
      "source_ids" : [
         "src-ubs-38-12",
         "src-ubs-38-18-19",
         "src-bsb-v59"
      ],
      "summary" : "The UBS handbook identifies the psalm’s snares and plots as conventional hostility imagery also used in other psalms. Neither Gospel passage cites Psalm 38, and the two incidents are different. The correspondence supports a broad Christian pattern but lacks features that identify these particular events in advance."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 38 predict plots against Jesus? The psalmist says enemies set traps and plan his ruin. Mark describes a covert plan to arrest and kill Jesus.",
            "body" : "The psalmist says enemies set traps and plan his ruin. Mark describes a covert plan to arrest and kill Jesus.",
            "heading" : "Did Psalm 38 predict plots against Jesus?"
         },
         {
            "alt_text" : "The stories share a pattern Gill connects the snares with schemes against Jesus. Matthew also describes a separate attempt to trap Jesus with a question.",
            "body" : "Gill connects the snares with schemes against Jesus. Matthew also describes a separate attempt to trap Jesus with a question.",
            "heading" : "The stories share a pattern"
         },
         {
            "alt_text" : "The danger is a recurring one Other psalms describe enemies setting traps too. Neither Gospel names Psalm 38 as its source. The comparison fits, but a specific forecast is not established.",
            "body" : "Other psalms describe enemies setting traps too. Neither Gospel names Psalm 38 as its source. The comparison fits, but a specific forecast is not established.",
            "heading" : "The danger is a recurring one"
         }
      ],
      "scripture_excerpt" : "Those who seek my life lay snares; those who wish me harm speak destruction, plotting deceit all day long.",
      "title" : "Enemies plotting against him",
      "website" : {
         "christian_case" : "Gill compares the psalm’s snares with schemes against Jesus. Mark describes plans to arrest and kill him; Matthew describes a separate attempt to trap him with a question.",
         "critical_case" : "Snares and deceit are recurring pictures of hostility in the Psalms. Neither Gospel names Psalm 38, and the two cited incidents differ. The connection fits a Christian pattern without identifying those events in advance.",
         "description" : "Did Psalm 38 predict plots against Jesus?",
         "summary" : "The plotting resembles opposition to Jesus, but the language describes a recurring danger.",
         "verdict" : "A documented Christian pattern connects the plotting enemies with opposition to Jesus. The language is recurring and does not establish a specific prediction of either Gospel incident.",
         "verdict_label" : "A recurring pattern of persecution"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-12-08",
         "author" : "John Gill",
         "checked" : true,
         "id" : "src-gill",
         "locator" : "Exposition of Psalm 38:12",
         "notes" : "Historical confessional interpretation. Actor descriptions are restated using the specific Gospel participants.",
         "publisher" : "OpenBible",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "Exposition of the Old Testament",
         "type" : "commentary",
         "url" : "https://www.openbible.com/gill/psalms/38.htm"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-38-12",
         "locator" : "Commentary on Psalm 38:12",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-3812/"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-38-18-19",
         "locator" : "Commentary on Psalm 38:18–19",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-3818-3819/"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 35:19–20; Psalm 38; Psalm 69:4–5; John 15:18–25; Luke 23:47–49; Mark 14:1–2; Matthew 22:15–22; 27:11–14; Acts 10:38–40",
         "notes" : "Checked against the pinned local BSB corpus; displayed text is BSB.",
         "publisher" : "BSB Publishing",
         "stance" : "primary_text",
         "tier" : 1,
         "title" : "Berean Standard Bible v5.9",
         "type" : "biblical_text",
         "url" : "https://github.com/BSB-publishing/bsb2usfm/releases/tag/v5.9"
      }
   ],
   "status" : "critical_case_complete",
   "strongest_case" : {
      "reasoning" : [
         "The psalm and Mark both portray enemies seeking the sufferer’s life.",
         "Matthew supplies a particularly clear example of entrapment through speech.",
         "Gill documents the Christian correspondence without restricting the pattern to one event."
      ],
      "source_ids" : [
         "src-gill",
         "src-bsb-v59"
      ],
      "summary" : "Gill explicitly compares the snares in Psalm 38:12 with schemes against Christ, while also applying the pattern to other believers. The two Gospel references supply complementary examples: planning a lethal arrest and laying a verbal trap. A Christian reader can see Jesus embodying the persecuted sufferer’s experience."
   },
   "textual_issues" : [],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "medium",
      "summary" : "A documented Christian pattern connects the plotting enemies with opposition to Jesus. The language is recurring and does not establish a specific prediction of either Gospel incident."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
