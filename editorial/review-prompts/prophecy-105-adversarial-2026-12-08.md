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

Seed-list wording: He went about doing good
OT reference: Psalms 38:20
Ps.38.20: Those who repay my good with evil attack me for pursuing the good.
NT reference: Acts 10:38
Acts.10.38: how God anointed Jesus of Nazareth with the Holy Spirit and with power, and how Jesus went around doing good and healing all who were oppressed by the devil, because God was with Him.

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
Acts.10.39: We are witnesses of all that He did, both in the land of the Jews and in Jerusalem. And although they put Him to death by hanging Him on a tree,
Acts.10.40: God raised Him up on the third day and caused Him to be seen —

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 38:20 is connected with Acts 10:38’s description of Jesus going around doing good.",
      "scope_notes" : "The psalm’s central complaint is good repaid with evil. Acts 10:38 describes healing; verse 39 adds Jesus’s execution. Assess the seed pairing without treating the word good as a distinctive prediction.",
      "type" : "thematic_parallel"
   },
   "claim_id" : "prophecy-105",
   "context" : {
      "shared_context_id" : "psalms-35-38",
      "summary" : "Psalm 38:20 says the speaker’s good conduct receives hostility in return. Acts 10:38 summarizes Jesus’s anointing, healing and good works; the next verse reports his death."
   },
   "critical_case" : {
      "reasoning" : [
         "Doing good is too general by itself to identify Jesus uniquely.",
         "The evil-for-good element requires context beyond the seed’s cited Acts verse.",
         "Literary dependence or intended allusion to Psalm 38 is unestablished."
      ],
      "source_ids" : [
         "src-ubs-38-20",
         "src-ubs-38-18-19",
         "src-bsb-v59"
      ],
      "summary" : "The pairing of Psalm 38:20 with Acts 10:38 establishes a broad moral resemblance. The Acts verse does not mention hostility or cite the psalm; its continuation adds death but does not identify the killers as the people Jesus had helped. Neither text supplies a distinctive connection proving a forecast. Gill’s fuller theological comparison remains available as Christian reception."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 38 predict Jesus doing good? The psalmist says enemies repay his good with evil. Acts says Jesus went around doing good and healing people.",
            "body" : "The psalmist says enemies repay his good with evil. Acts says Jesus went around doing good and healing people.",
            "heading" : "Did Psalm 38 predict Jesus doing good?"
         },
         {
            "alt_text" : "The wider Christian comparison makes sense Gill connects good repaid with evil to Jesus’s healing and persecution. The next verse in Acts also reports Jesus’s death.",
            "body" : "Gill connects good repaid with evil to Jesus’s healing and persecution. The next verse in Acts also reports Jesus’s death.",
            "heading" : "The wider Christian comparison makes sense"
         },
         {
            "alt_text" : "Doing good is a broad resemblance The cited Acts verse does not mention hostile repayment or name Psalm 38. The connection is a moral theme rather than evidence of a specific forecast.",
            "body" : "The cited Acts verse does not mention hostile repayment or name Psalm 38. The connection is a moral theme rather than evidence of a specific forecast.",
            "heading" : "Doing good is a broad resemblance"
         }
      ],
      "scripture_excerpt" : "Those who repay my good with evil attack me for pursuing the good.",
      "title" : "Doing good despite hostility",
      "website" : {
         "christian_case" : "Gill connects this verse through Psalm 35:12 with Jesus doing good and receiving persecution in return. Acts describes Jesus healing people and then, in the following verse, being killed.",
         "critical_case" : "Acts 10:38 says Jesus did good; it does not cite Psalm 38 or mention hostility. Verse 39 adds his death, but does not identify the killers as those he helped. The shared moral theme is too broad to establish this as a forecast.",
         "description" : "Did Psalm 38 predict Jesus going around doing good?",
         "summary" : "The shared goodness is real, but the cited Acts verse omits the psalm’s central complaint about hostile repayment.",
         "verdict" : "Jesus’s good works fit the psalm’s moral theme, and the wider story permits a Christian comparison of good repaid with evil. The seed’s cited pairing establishes neither a distinctive allusion nor an advance prediction.",
         "verdict_label" : "A broad moral resemblance"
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
         "locator" : "Exposition of Psalm 38:20, cross-reference to Psalm 35:12",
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
         "author" : "John Gill",
         "checked" : true,
         "id" : "src-gill-ps35",
         "locator" : "Exposition of Psalm 35:12",
         "notes" : "Explicitly connects good repaid with evil to Jesus’s healing, persecution and death.",
         "publisher" : "Bible Hub",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "Exposition of the Old Testament",
         "type" : "commentary",
         "url" : "https://biblehub.com/commentaries/gill/psalms/35.htm"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-38-20",
         "locator" : "Commentary on Psalm 38:20",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-3820/"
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
         "Gill provides a documented interpretive route from Psalm 38:20 to Jesus through the parallel Psalm 35:12.",
         "Acts 10:38 establishes benevolent healing and verse 39 adds execution.",
         "The psalm’s personal confession does not invalidate its claim to have treated particular enemies well."
      ],
      "source_ids" : [
         "src-gill",
         "src-gill-ps35",
         "src-bsb-v59"
      ],
      "summary" : "Gill’s exposition of Psalm 38:20 refers readers to Psalm 35:12, where he explicitly compares David’s good being repaid with evil to Jesus’s healing and subsequent persecution and death. Read with Acts 10:39, the claim is stronger than a bare shared adjective: benevolence is followed by hostile treatment."
   },
   "textual_issues" : [
      {
         "issue" : "The UBS handbook records a reading of the final clause as seeking the opponents’ good alongside pursuing good. Both retain benevolence met with hostility; neither specifies Jesus’s healing ministry.",
         "significance" : "minor",
         "source_ids" : [
            "src-ubs-38-20"
         ]
      }
   ],
   "verdict" : {
      "category" : "thematic_parallel_only",
      "confidence" : "high",
      "summary" : "Jesus’s good works fit the psalm’s moral theme, and the wider story permits a Christian comparison of good repaid with evil. The seed’s cited pairing establishes neither a distinctive allusion nor an advance prediction."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
