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

Seed-list wording: "He trusted in God, let Him deliver him"
OT reference: Psalms 31:14-15
Ps.31.14: But I trust in You, O LORD; I say, “You are my God.”
Ps.31.15: My times are in Your hands; deliver me from my enemies and from those who pursue me.
NT reference: Matthew 27:43
Matt.27.43: He trusts in God. Let God deliver Him now if He wants Him. For He said, ‘I am the Son of God.’”
  Note: Psalm 22:8

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 31:14–15 predicted the mockers' words ‘He trusted in God; let Him deliver Him’ in Matthew 27:43.",
      "scope_notes" : "Psalm 31 contains first-person trust and a plea for deliverance. Matthew 27:43 closely echoes the third-person taunt in Psalm 22:8, which the BSB itself notes.",
      "type" : "misattributed_source"
   },
   "claim_id" : "prophecy-098",
   "context" : {
      "shared_context_id" : "psalms-31-35",
      "summary" : "Psalm 31's speaker tells God directly that he trusts him and asks for rescue. Matthew's mockers challenge God to rescue Jesus using wording closely matching Psalm 22:8, amid several other Psalm 22 echoes."
   },
   "critical_case" : {
      "reasoning" : [
         "Matthew 27:43 closely matches Psalm 22:8 in content and perspective.",
         "Matthew's surrounding crucifixion scene repeatedly uses Psalm 22.",
         "Psalm 31 lacks enemies voicing the challenge."
      ],
      "source_ids" : [
         "src-htr-ps22",
         "src-bsb-v59"
      ],
      "summary" : "The distinctive wording and speaker shift in Matthew come from Psalm 22:8: there enemies say that the sufferer trusts God and challenge God to rescue him. Psalm 31 is the sufferer's own prayer to God. It offers a parallel theme but is not the source of this taunt."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "body" : "Psalm 31 says, ‘I trust in You.’ Matthew’s mockers say Jesus trusted God and challenge God to rescue him.",
            "heading" : "Did Psalm 31 predict this taunt?"
         },
         {
            "body" : "Both texts picture trust under deadly pressure. Luke also uses Psalm 31 elsewhere in Jesus’s passion.",
            "heading" : "The theme does fit"
         },
         {
            "body" : "Psalm 22 has enemies saying this exact kind of taunt. Psalm 31 is the sufferer speaking directly to God.",
            "heading" : "But Matthew echoes Psalm 22"
         }
      ],
      "scripture_excerpt" : "But I trust in You, O LORD; I say, “You are my God.”",
      "title" : "He trusted in God",
      "website" : {
         "christian_case" : "Psalm 31 portrays a persecuted person trusting God for deliverance. Luke uses the psalm elsewhere in the passion, so it belongs to the wider scriptural picture of Jesus.",
         "critical_case" : "Matthew's enemies speak in the third person and challenge God to rescue Jesus. That closely matches Psalm 22:8, while Psalm 31 is the sufferer's own first-person prayer.",
         "description" : "Did Psalm 31 predict the taunt ‘He trusted in God’?",
         "summary" : "Psalm 31 shares the theme, but Matthew's distinctive taunt comes from Psalm 22.",
         "verdict" : "Psalm 31 offers a related trust theme. Psalm 22:8 is the identifiable source of Matthew 27:43's wording.",
         "verdict_label" : "The wrong psalm"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-11-29",
         "author" : "Reinhard G. Kratz",
         "checked" : true,
         "id" : "src-htr-ps22",
         "locator" : "Matthew 27:43 and Psalm 22:8",
         "notes" : "Identifies Matthew's passion use of Psalm 22, including the mockers' words.",
         "publisher" : "Harvard Theological Review",
         "stance" : "critical_case",
         "tier" : 1,
         "title" : "No Ordinary Lament: Relecture and the Identity of the Distressed in Psalm 22",
         "type" : "journal_article",
         "url" : "https://www.cambridge.org/core/journals/harvard-theological-review/article/abs/no-ordinary-lament-relecture-and-the-identity-of-the-distressed-in-psalm-22/0368E6B75DBD18DC305A5D4B238EDD71"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "Jan Dochhorn",
         "checked" : true,
         "id" : "src-dochhorn-ps31",
         "locator" : "Psalm 31 in passion reception",
         "notes" : "Supports the wider Psalm 31 passion context, not this precise wording.",
         "publisher" : "Zeitschrift für die neutestamentliche Wissenschaft",
         "stance" : "supportive",
         "tier" : 1,
         "title" : "‘Father, into your hands I commit my spirit’: Luke 23:46 and the reception of Psalm 31:6",
         "type" : "journal_article",
         "url" : "https://www.mohrsiebeck.com/en/article/vater-in-deine-haende-uebergebe-ich-meinen-geist-das-kreuzeswort-jesu-in-lk-2346-und-die-rezeption-von-ps-316-im-fruehen-judentum-und-christentum-101628186870311798825277/"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 31:14–15; Psalm 22:7–8; Matthew 27:39–46",
         "notes" : "The BSB cross-reference at Matthew 27:43 names Psalm 22:8.",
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
         "Both passages centre trust in God under mortal threat.",
         "Luke explicitly applies Psalm 31 to Jesus's passion.",
         "Multiple lament psalms can shape one Gospel scene."
      ],
      "source_ids" : [
         "src-dochhorn-ps31",
         "src-htr-ps22",
         "src-bsb-v59"
      ],
      "summary" : "Psalm 31 supplies a genuine passion theme: a persecuted righteous person places his life in God's hands and seeks deliverance. Matthew's taunt attacks exactly this kind of trust, so the passage can contribute to a wider lament-psalm portrait of Jesus."
   },
   "textual_issues" : [],
   "verdict" : {
      "category" : "misattributed_source",
      "confidence" : "high",
      "summary" : "Psalm 31 shares the trust-and-deliverance theme, but Matthew's wording is a clear echo of Psalm 22:8. The claim assigns the taunt to the wrong psalm."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
