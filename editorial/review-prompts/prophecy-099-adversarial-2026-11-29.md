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

Seed-list wording: Not a bone of Him broken
OT reference: Psalms 34:20
Ps.34.20: He protects all his bones; not one of them will be broken.
  Note: Cited in John 19:36
NT reference: John 19:31-36
John.19.31: It was the day of Preparation, and the next day was a High Sabbath. In order that the bodies would not remain on the cross during the Sabbath, the Jews asked Pilate to have the legs broken and the bodies removed.
John.19.32: So the soldiers came and broke the legs of the first man who had been crucified with Jesus, and those of the other.
John.19.33: But when they came to Jesus and saw that He was already dead, they did not break His legs.
John.19.34: Instead, one of the soldiers pierced His side with a spear, and immediately blood and water flowed out.
John.19.35: The one who saw it has testified to this, and his testimony is true. He knows that he is telling the truth, so that you also may believe.
John.19.36: Now these things happened so that the Scripture would be fulfilled: “Not one of His bones will be broken.”
  Note: Psalm 34:20; see also Exodus 12:46 and Numbers 9:12.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 34:20 predicted that none of Jesus's bones would be broken, fulfilled in John 19:31–36.",
      "scope_notes" : "John explicitly calls the unbroken bones fulfilment of Scripture. His wording may derive from Psalm 34:20, the Passover rules in Exodus 12:46 and Numbers 9:12, or a deliberate combination.",
      "type" : "explicit_nt_fulfilment_with_source_ambiguity"
   },
   "claim_id" : "prophecy-099",
   "context" : {
      "shared_context_id" : "psalms-31-35",
      "summary" : "Psalm 34 promises that God delivers the righteous sufferer and protects all his bones. John says soldiers did not break Jesus's legs and explicitly presents the event as fulfilment of Scripture, in a Gospel rich with Passover imagery."
   },
   "critical_case" : {
      "reasoning" : [
         "The psalm promises rescue to righteous people generally.",
         "Jesus dies, unlike the protected speaker's expected deliverance.",
         "Competing or combined Passover sources prevent exclusive attribution to Psalm 34."
      ],
      "source_ids" : [
         "src-grigsby-john19",
         "src-bsb-v59"
      ],
      "summary" : "Psalm 34 is a general assurance of divine protection, not a future oracle, and it does not say the sufferer dies while his bones remain intact. John's exact source is disputed because the Passover regulations say no bone of the animal may be broken. The match therefore establishes John's explicit interpretation more securely than independent advance prediction."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "body" : "Psalm 34 says not one bone of the righteous sufferer is broken. John says Jesus’s legs were left intact.",
            "heading" : "John says Scripture was fulfilled"
         },
         {
            "body" : "John highlights the detail and calls it fulfilment. Passover rules about unbroken bones deepen the Christian case.",
            "heading" : "The match is unusually strong"
         },
         {
            "body" : "Psalm 34 promises rescue; Passover describes an animal. John may combine both, but neither began as a crucifixion forecast.",
            "heading" : "But which Scripture did John mean?"
         }
      ],
      "scripture_excerpt" : "He protects all his bones; not one of them will be broken.",
      "title" : "Not one bone broken",
      "website" : {
         "christian_case" : "Psalm 34 says God protects every bone of the righteous sufferer. John reports that Jesus's legs remained unbroken and deliberately calls this fulfilment of Scripture. The Passover rules add a second powerful layer.",
         "critical_case" : "Psalm 34 promises protection generally and does not describe a death. John may be quoting the Passover rule instead—or combining both texts—so his claim establishes explicit Christian interpretation rather than Psalm 34 as a standalone forecast.",
         "description" : "Did Psalm 34 predict Jesus's unbroken bones?",
         "summary" : "John explicitly calls the detail fulfilled Scripture, though the source and kind of fulfilment need care.",
         "verdict" : "The link is intentional and unusually specific in John. Psalm 34's original promise and the competing Passover source make this strong typology rather than an exclusive prior prediction.",
         "verdict_label" : "Explicit fulfilment, combined imagery"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-11-29",
         "author" : "Bruce H. Grigsby",
         "checked" : true,
         "id" : "src-grigsby-john19",
         "locator" : "pp. 51–80; notes 75–79 on John 19:36",
         "notes" : "Surveys Psalm and Passover source options and favours a Passover background while acknowledging competition.",
         "publisher" : "Journal for the Study of the New Testament",
         "stance" : "both",
         "tier" : 1,
         "title" : "The Cross as an Expiatory Sacrifice in the Fourth Gospel",
         "type" : "journal_article",
         "url" : "https://journals.sagepub.com/doi/10.1177/0142064X8200501505"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 34; Exodus 12:46; Numbers 9:12; John 19:31–37",
         "notes" : "John's fulfilment statement and the three source candidates checked locally.",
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
         "The correspondence concerns a concrete and unusual detail.",
         "John himself labels it scriptural fulfilment.",
         "Psalm 34 and Passover jointly strengthen John's portrayal of the righteous sufferer and sacrificial victim."
      ],
      "source_ids" : [
         "src-grigsby-john19",
         "src-bsb-v59"
      ],
      "summary" : "This is one of the strongest New Testament fulfilment claims: the unusual physical detail matches Psalm 34:20 closely, John draws attention to eyewitness testimony, and he explicitly says Scripture was fulfilled. Psalm 34's righteous sufferer and Passover's unbroken animal can converge in Jesus."
   },
   "textual_issues" : [
      {
         "issue" : "John 19:36 does not name its scriptural source; Psalm 34:20, Exodus 12:46 and Numbers 9:12 all contribute relevant wording and imagery.",
         "significance" : "The ambiguity strengthens a combined christological reading but weakens the claim that Psalm 34 alone made a distinct prediction."
      }
   ],
   "verdict" : {
      "category" : "explicit_nt_typology_not_original_prediction",
      "confidence" : "high",
      "summary" : "John explicitly treats Jesus's unbroken bones as scriptural fulfilment, probably combining righteous-sufferer and Passover imagery. Psalm 34 itself gives a general promise of protection rather than a unique forecast of crucifixion."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
