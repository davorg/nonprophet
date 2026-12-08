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

Seed-list wording: Silent before His accusers
OT reference: Psalms 38:12-13
Ps.38.12: Those who seek my life lay snares; those who wish me harm speak destruction, plotting deceit all day long.
Ps.38.13: But like a deaf man, I do not hear; and like a mute man, I do not open my mouth.
NT reference: Matthew 27:12-14
Matt.27.12: And when He was accused by the chief priests and elders, He gave no answer.
Matt.27.13: Then Pilate asked Him, “Do You not hear how many charges they are bringing against You?”
Matt.27.14: But Jesus gave no answer, not even to a single charge, much to the governor’s amazement.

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
Matt.27.11: Meanwhile Jesus stood before the governor, who questioned Him: “Are You the King of the Jews?” “You have said so,” Jesus replied.
Isa.53.7: He was oppressed and afflicted, yet He did not open His mouth. He was led like a lamb to the slaughter, and as a sheep before her shearers is silent, so He did not open His mouth.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 38:12–13 is connected with Jesus’s refusal to answer accusations before Pilate in Matthew 27:12–14.",
      "scope_notes" : "Jesus answers Pilate in Matthew 27:11; the silence concerns the accusations, not every utterance during the hearing. Isaiah 53:7 supplies another scriptural silence motif.",
      "type" : "later_christian_typology"
   },
   "claim_id" : "prophecy-104",
   "context" : {
      "shared_context_id" : "psalms-35-38",
      "summary" : "Psalm 38:12–15 places the speaker’s silence amid hostile plots and hope that God will answer. Matthew 27:11–14 contrasts Jesus’s reply to Pilate with his refusal to answer the accusations."
   },
   "critical_case" : {
      "reasoning" : [
         "Matthew’s silence is limited by the preceding reply to Pilate.",
         "A defensible Christian comparison does not demonstrate a specific advance forecast.",
         "Personal confession in the psalm belongs to its original speaker; typology can preserve differences."
      ],
      "source_ids" : [
         "src-ubs-38-13-14",
         "src-ubs-38-18-19",
         "src-bsb-v59"
      ],
      "summary" : "The psalm describes the speaker acting as if unable to hear or speak; the UBS handbook reads it as refusal to answer slander. Matthew does not cite Psalm 38. Isaiah 53:7 offers another relevant silence text. The psalm’s confession of sin also prevents treating the entire voice as an uncomplicated account of Jesus, though selective correspondence remains possible."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 38 predict Jesus staying silent? The psalmist describes giving no reply while enemies plot against him. Matthew says Jesus did not answer the accusations before Pilate.",
            "body" : "The psalmist describes giving no reply while enemies plot against him. Matthew says Jesus did not answer the accusations before Pilate.",
            "heading" : "Did Psalm 38 predict Jesus staying silent?"
         },
         {
            "alt_text" : "The comparison is close Spurgeon explicitly connects the two scenes. Both show a sufferer refusing to answer hostile charges.",
            "body" : "Spurgeon explicitly connects the two scenes. Both show a sufferer refusing to answer hostile charges.",
            "heading" : "The comparison is close"
         },
         {
            "alt_text" : "The psalm does not identify the hearing Matthew never names Psalm 38. Jesus also answers Pilate’s earlier question, so the silence concerns the charges rather than the whole hearing.",
            "body" : "Matthew never names Psalm 38. Jesus also answers Pilate’s earlier question, so the silence concerns the charges rather than the whole hearing.",
            "heading" : "The psalm does not identify the hearing"
         }
      ],
      "scripture_excerpt" : "But like a deaf man, I do not hear; and like a mute man, I do not open my mouth.",
      "title" : "Silent before his accusers",
      "website" : {
         "christian_case" : "Spurgeon explicitly compares the psalmist’s silence with Jesus before Pilate. In each scene the sufferer gives no answer to hostile accusations.",
         "critical_case" : "The psalm concerns its own troubled speaker, who also confesses sin. Matthew does not cite Psalm 38, and Isaiah 53 has another silence image. Jesus answers Pilate in the preceding verse; his silence concerns the charges.",
         "description" : "Did Psalm 38 predict Jesus’s silence before Pilate?",
         "summary" : "Jesus’s silence fits a longstanding Christian reading, but Matthew does not identify this psalm as a prediction.",
         "verdict" : "The silence before hostile accusations is a close, documented Christian correspondence. Matthew does not establish Psalm 38 as its source, and a specific forecast is not demonstrated.",
         "verdict_label" : "A close Christian correspondence"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-12-08",
         "author" : "Charles H. Spurgeon",
         "checked" : true,
         "id" : "src-spurgeon",
         "locator" : "Exposition of vv. 13–15 and 18",
         "notes" : "Historical confessional interpretation; not evidence of an independently predicted event.",
         "publisher" : "Spurgeon Archive",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "The Treasury of David",
         "type" : "commentary",
         "url" : "https://archive.spurgeon.org/treasury/ps038.php"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-38-13-14",
         "locator" : "Commentary on Psalm 38:13–14",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-3813-3814/"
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
         "The correspondence concerns silence in the face of hostile charges.",
         "Spurgeon directly documents this Christian interpretation.",
         "A Christian pattern need not require the psalm to be an explicit future oracle."
      ],
      "source_ids" : [
         "src-spurgeon",
         "src-bsb-v59"
      ],
      "summary" : "Spurgeon explicitly calls the psalmist’s silence a type of Jesus’s silence before Pilate. Both portray a sufferer who does not rebut hostile accusations. The nearby appeal to God in Psalm 38:15 makes the silence compatible with entrusting vindication to God rather than mere inability to speak."
   },
   "textual_issues" : [
      {
         "issue" : "The comparisons with a person unable to hear or speak describe giving no reply; the UBS handbook distinguishes acting in this way from literal inability. BSB’s repeated like preserves the comparison.",
         "significance" : "minor",
         "source_ids" : [
            "src-ubs-38-13-14",
            "src-bsb-v59"
         ]
      }
   ],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "medium",
      "summary" : "The silence before hostile accusations is a close, documented Christian correspondence. Matthew does not establish Psalm 38 as its source, and a specific forecast is not demonstrated."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
