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

Seed-list wording: He was hated without a cause
OT reference: Psalms 35:19
Ps.35.19: Let not my enemies gloat over me without cause, nor those who hate me without reason wink in malice.
  Note: See John 15:25.
NT reference: John 15:25
John.15.25: But this is to fulfill what is written in their Law: ‘They hated Me without reason.’
  Note: See Psalm 35:19, Psalm 38:19, and Psalm 69:4.

## Additional context selected by the drafting editor

Ps.35.20: For they do not speak peace, but they devise deceitful schemes against those who live quietly in the land.
Ps.69.4: Those who hate me without cause outnumber the hairs of my head; many are those who would destroy me — my enemies for no reason. Though I did not steal, I must repay.
  Note: See John 15:25
Ps.69.5: You know my folly, O God, and my guilt is not hidden from You.
John.15.18: If the world hates you, understand that it hated Me first.
John.15.24: If I had not done among them the works that no one else did, they would not be guilty of sin; but now they have seen and hated both Me and My Father.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "John 15:25 applies scriptural words about undeserved hatred to Jesus; the seed list connects this fulfilment to Psalm 35:19.",
      "scope_notes" : "Test whether the explicit Gospel application establishes a specific advance prediction. The seed wording itself does not distinguish prediction from typological fulfilment. Psalm 69:4 is another possible source of the quotation.",
      "type" : "nt_rereading"
   },
   "claim_id" : "prophecy-101",
   "context" : {
      "shared_context_id" : "psalms-35-38",
      "summary" : "Psalm 35:19 asks God to stop the speaker’s enemies gloating over him. John 15:18–25 presents Jesus preparing his followers for opposition and explaining the hatred directed at him and his Father."
   },
   "critical_case" : {
      "reasoning" : [
         "John’s fulfilment claim is real, but literary application and advance prediction are separate conclusions.",
         "The local psalmic context concerns the speaker’s own predicament.",
         "More than one psalm can supply the quoted words; this list entry should not be counted as an independent prediction merely because it has a separate number."
      ],
      "source_ids" : [
         "src-ubs-35-19",
         "src-bsb-v59"
      ],
      "summary" : "Psalm 35:19 is a plea about the speaker’s enemies, with no explicit identification of a future Messiah. John supplies the application to Jesus. Because Psalm 69:4 contains the same hatred motif, the quotation cannot establish Psalm 35 as its sole source. This supports a deliberate Christian rereading rather than demonstrating a specific forecast."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 35 predict hatred of Jesus? Psalm 35 describes hatred without reason. In John, Jesus says those words are fulfilled in the hatred directed at him.",
            "body" : "Psalm 35 describes hatred without reason. In John, Jesus says those words are fulfilled in the hatred directed at him.",
            "heading" : "Did Psalm 35 predict hatred of Jesus?"
         },
         {
            "alt_text" : "John makes the connection himself This is an explicit use of Scripture. Christians see Jesus completing the earlier pattern of undeserved rejection.",
            "body" : "This is an explicit use of Scripture. Christians see Jesus completing the earlier pattern of undeserved rejection.",
            "heading" : "John makes the connection himself"
         },
         {
            "alt_text" : "The application comes in John The psalm asks for help against its speaker’s enemies. John applies its language to Jesus. Psalm 69 also contains the same words about hatred.",
            "body" : "The psalm asks for help against its speaker’s enemies. John applies its language to Jesus. Psalm 69 also contains the same words about hatred.",
            "heading" : "The application comes in John"
         }
      ],
      "scripture_excerpt" : "Let not my enemies gloat over me without cause, nor those who hate me without reason wink in malice.",
      "title" : "Hated without a cause",
      "website" : {
         "christian_case" : "John says the hatred of Jesus fulfils Scripture. Gill connects this statement with Psalm 35:19: Jesus embodies the earlier sufferer’s undeserved rejection.",
         "critical_case" : "Psalm 35 is a prayer about its speaker’s enemies. John applies that language to Jesus, and Psalm 69:4 is another possible source. The quotation establishes a Christian reading more directly than a separate prediction.",
         "description" : "Did Psalm 35 predict that Jesus would be hated?",
         "summary" : "John explicitly applies this scriptural pattern to Jesus, but the psalm does not identify him in advance.",
         "verdict" : "John explicitly presents the hatred of Jesus as scriptural fulfilment. That meaningful Christian application is clear; a distinct prediction in Psalm 35:19 is not established.",
         "verdict_label" : "Explicit fulfilment through a later application"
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
         "locator" : "Introduction and exposition of Psalm 35:19",
         "notes" : "Historical confessional interpretation. Actor descriptions are restated using the specific Gospel participants.",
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
         "id" : "src-ubs-35-19",
         "locator" : "Commentary on Psalm 35:19",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-3519/"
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
         "This is explicit scriptural fulfilment in John, not an incidental resemblance.",
         "A Davidic sufferer can function as a pattern whose fullest embodiment is Jesus.",
         "The quotation can draw on a shared psalmic motif without naming one psalm exclusively."
      ],
      "source_ids" : [
         "src-gill",
         "src-bsb-v59"
      ],
      "summary" : "John explicitly uses a fulfilment formula and gives Jesus the psalmic language of undeserved hatred. Gill identifies Psalm 35:19 as a passage Jesus applies to himself. A Christian reading sees David’s experience brought to its fullest expression in the rejected Messiah."
   },
   "textual_issues" : [],
   "verdict" : {
      "category" : "retrospective_rereading",
      "confidence" : "high",
      "summary" : "John explicitly presents the hatred of Jesus as scriptural fulfilment. That meaningful Christian application is clear; a distinct prediction in Psalm 35:19 is not established."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
