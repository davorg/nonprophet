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

Seed-list wording: His acquaintances fled from Him
OT reference: Psalms 31:11
Ps.31.11: Among all my enemies I am a disgrace, and among my neighbors even more. I am dreaded by my friends — they flee when they see me on the street.
NT reference: Mark 14:50
Mark.14.50: Then everyone deserted Him and fled.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 31:11 predicted that Jesus's acquaintances would flee from him, fulfilled when the disciples deserted him in Mark 14:50.",
      "scope_notes" : "The psalm describes the speaker's neighbours and friends avoiding him in public. Mark describes Jesus's disciples fleeing at his arrest but does not cite the psalm.",
      "type" : "righteous_sufferer_typology"
   },
   "claim_id" : "prophecy-096",
   "context" : {
      "shared_context_id" : "psalms-31-35",
      "summary" : "Psalm 31's persecuted speaker has become an object of dread even to friends and neighbours. In Mark, Jesus's disciples flee when he is arrested, fulfilling his own immediate prediction in Mark 14:27 rather than an identified Psalm 31 citation."
   },
   "critical_case" : {
      "reasoning" : [
         "The psalm speaks in the present about its own sufferer.",
         "Mark's people and setting differ from friends fleeing on the street.",
         "No distinctive wording or citation connects the texts."
      ],
      "source_ids" : [
         "src-broadhead-mark",
         "src-workingpreacher-ps31",
         "src-bsb-v59"
      ],
      "summary" : "Being avoided by frightened acquaintances is a common feature of persecution, not a distinctive future sign. Psalm 31 describes the speaker's existing distress; Mark neither quotes the verse nor uses its wording, and directly frames the disciples' flight through Jesus's prediction that they would fall away."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "body" : "The psalmist says his friends avoid him. Mark says every disciple deserted Jesus and fled.",
            "heading" : "Did Psalm 31 predict the disciples fleeing?"
         },
         {
            "body" : "Luke also uses Psalm 31 in Jesus’s final prayer. Christians can see Jesus as its abandoned righteous sufferer.",
            "heading" : "The wider pattern fits"
         },
         {
            "body" : "The psalm describes friends avoiding someone in public. Mark describes disciples fleeing an arrest and never cites this verse.",
            "heading" : "But the match is broad"
         }
      ],
      "scripture_excerpt" : "I am dreaded by my friends—they flee when they see me on the street.",
      "title" : "Friends flee the sufferer",
      "website" : {
         "christian_case" : "Psalm 31 portrays a faithful sufferer deserted by friends. Luke uses this same psalm in Jesus's final prayer, making its wider passion pattern a meaningful fit for the disciples' flight.",
         "critical_case" : "The psalm describes friends already avoiding its speaker in public. Mark describes disciples fleeing an arrest, uses no wording from this verse and points instead to Jesus's own prediction that they would fall away.",
         "description" : "Did Psalm 31 predict the disciples fleeing from Jesus?",
         "summary" : "Jesus fits the psalm's picture of an abandoned righteous sufferer, but the resemblance is broad.",
         "verdict" : "Psalm 31 helps Christians picture Jesus as the deserted righteous sufferer. Verse 11 does not specifically forecast Mark's arrest scene.",
         "verdict_label" : "A broad abandonment pattern"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-11-29",
         "author" : "Jan Dochhorn",
         "checked" : true,
         "id" : "src-dochhorn-ps31",
         "locator" : "reception of Psalm 31 in the passion tradition",
         "notes" : "Supports a genuine wider passion setting for Psalm 31.",
         "publisher" : "Zeitschrift für die neutestamentliche Wissenschaft",
         "stance" : "supportive",
         "tier" : 1,
         "title" : "‘Father, into your hands I commit my spirit’: Luke 23:46 and the reception of Psalm 31:6",
         "type" : "journal_article",
         "url" : "https://www.mohrsiebeck.com/en/article/vater-in-deine-haende-uebergebe-ich-meinen-geist-das-kreuzeswort-jesu-in-lk-2346-und-die-rezeption-von-ps-316-im-fruehen-judentum-und-christentum-101628186870311798825277/"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "Edwin K. Broadhead",
         "checked" : true,
         "id" : "src-broadhead-mark",
         "locator" : "Mark 14:43–53a; abandonment by the disciples",
         "notes" : "Treats the flight as part of Mark's arrest and abandonment sequence.",
         "publisher" : "Society of Biblical Literature",
         "stance" : "both",
         "tier" : 2,
         "title" : "Mark",
         "type" : "academic_book",
         "url" : "https://www.sbl-site.org/wp-content/uploads/2025/01/Broadhead_MARK.pdf"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "Rolf Jacobson",
         "checked" : true,
         "id" : "src-workingpreacher-ps31",
         "locator" : "Psalm 31 as individual lament and trust",
         "notes" : "Places the prayer in the psalmist's lived danger.",
         "publisher" : "Working Preacher",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "Commentary on Psalm 31:1–5, 15–16",
         "type" : "commentary",
         "url" : "https://www.workingpreacher.org/commentaries/revised-common-lectionary/fifth-sunday-of-easter/commentary-on-psalm-311-5-15-16-2"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 31; Mark 14:27, 43–52; Luke 23:46",
         "notes" : "Wording and contexts checked locally.",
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
         "Both speakers are deserted under mortal threat.",
         "Luke 23:46 confirms early Christian use of Psalm 31 in the passion.",
         "The shared social abandonment strengthens the righteous-sufferer pattern."
      ],
      "source_ids" : [
         "src-dochhorn-ps31",
         "src-broadhead-mark",
         "src-bsb-v59"
      ],
      "summary" : "Jesus closely inhabits Psalm 31's portrait of the abandoned righteous sufferer. Luke explicitly uses the same psalm for his final prayer, so applying its surrounding isolation language to the passion is a coherent whole-psalm reading."
   },
   "textual_issues" : [],
   "verdict" : {
      "category" : "thematic_parallel_only",
      "confidence" : "high",
      "summary" : "Jesus fits Psalm 31's broad pattern of a righteous sufferer abandoned by others. The ordinary motif, changed setting and absence of literary linkage do not make verse 11 a specific prediction of Mark 14:50."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
