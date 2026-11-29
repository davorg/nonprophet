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

Seed-list wording: They took counsel to put Him to death
OT reference: Psalms 31:13
Ps.31.13: For I hear the slander of many; there is terror on every side. They conspire against me and plot to take my life.
NT reference: Matthew 27:1
Matt.27.1: When morning came, all the chief priests and elders of the people conspired against Jesus to put Him to death.
NT reference: John 11:53
John.11.53: So from that day on they plotted to kill Him.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 31:13 predicted that religious leaders would conspire to put Jesus to death, fulfilled in Matthew 27:1 and John 11:53.",
      "scope_notes" : "Psalm 31 describes a present plot against the psalmist. The Gospels use ordinary conspiracy language and do not cite this verse.",
      "type" : "righteous_sufferer_typology"
   },
   "claim_id" : "prophecy-097",
   "context" : {
      "shared_context_id" : "psalms-31-35",
      "summary" : "Surrounded by slander and terror, Psalm 31's speaker reports enemies plotting to take his life. Matthew and John describe leaders deciding to kill Jesus."
   },
   "critical_case" : {
      "reasoning" : [
         "The verse is present lament, not future oracle.",
         "The shared action is common and verbally generic.",
         "The Gospel plot has its own narrative and political causes."
      ],
      "source_ids" : [
         "src-workingpreacher-ps31",
         "src-saet-trial",
         "src-bsb-v59"
      ],
      "summary" : "Psalm 31 reports a crisis already happening to its speaker and identifies no future victim. Plots to kill are common in persecution narratives, and neither Gospel quotes or alludes distinctively to this verse. Luke's use of another line supports typology, not prediction of every event in the psalm."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "body" : "The psalmist says enemies conspire to take his life. Matthew and John describe leaders plotting Jesus’s death.",
            "heading" : "Did Psalm 31 predict the plot to kill Jesus?"
         },
         {
            "body" : "Psalm 31 joins slander, a death plot and trust in God. Luke also gives part of this psalm to Jesus.",
            "heading" : "The passion pattern is strong"
         },
         {
            "body" : "The psalm describes its own speaker’s crisis. Neither Gospel quotes this verse or presents the plot as its fulfilment.",
            "heading" : "But death plots are not unique"
         }
      ],
      "scripture_excerpt" : "They conspire against me and plot to take my life.",
      "title" : "They plot to take my life",
      "website" : {
         "christian_case" : "Psalm 31 combines slander, a conspiracy to kill and trust in God. The Gospel passion gives Jesus that same pattern, and Luke explicitly places another line from this psalm on his lips.",
         "critical_case" : "The psalm reports a plot already threatening its speaker. Conspiracies to kill are not unique, and neither Matthew nor John identifies this verse as a forecast of their events.",
         "description" : "Did Psalm 31 predict the plot to kill Jesus?",
         "summary" : "The death plot makes Jesus a strong example of the psalm's persecuted righteous person, not its uniquely predicted subject.",
         "verdict" : "Jesus meaningfully embodies Psalm 31's righteous sufferer. Verse 13 does not distinctly predict the later council against him.",
         "verdict_label" : "Strong pattern, not prediction"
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
         "locator" : "Psalm 31 and the persecuted righteous one",
         "notes" : "Supports a real early reception context.",
         "publisher" : "Zeitschrift für die neutestamentliche Wissenschaft",
         "stance" : "supportive",
         "tier" : 1,
         "title" : "‘Father, into your hands I commit my spirit’: Luke 23:46 and the reception of Psalm 31:6",
         "type" : "journal_article",
         "url" : "https://www.mohrsiebeck.com/en/article/vater-in-deine-haende-uebergebe-ich-meinen-geist-das-kreuzeswort-jesu-in-lk-2346-und-die-rezeption-von-ps-316-im-fruehen-judentum-und-christentum-101628186870311798825277/"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "Helen K. Bond",
         "checked" : true,
         "id" : "src-saet-trial",
         "locator" : "Gospel trial narratives; John 11:47–53",
         "notes" : "Places John's council decision and the Synoptic proceedings in their narrative settings.",
         "publisher" : "St Andrews Encyclopaedia of Theology",
         "stance" : "both",
         "tier" : 2,
         "title" : "The Trial and Death of Jesus",
         "type" : "academic_reference",
         "url" : "https://www.saet.ac.uk/Christianity/TrialandDeathofJesus"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "Rolf Jacobson",
         "checked" : true,
         "id" : "src-workingpreacher-ps31",
         "locator" : "lament, danger and trust",
         "notes" : "Reads the psalm as the prayer of a person in distress.",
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
         "locator" : "Psalm 31; Matthew 26:3–5; 27:1; John 11:45–53",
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
         "Both texts feature an organized death plot against a righteous sufferer.",
         "Psalm 31's trust language is explicitly applied to Jesus in Luke.",
         "The surrounding slander, conspiracy and trust form a coherent passion pattern."
      ],
      "source_ids" : [
         "src-dochhorn-ps31",
         "src-saet-trial",
         "src-bsb-v59"
      ],
      "summary" : "The correspondence joins more than a generic threat: a slandered righteous sufferer hears a collective plot against his life, yet entrusts himself to God. Jesus's passion follows that sequence, and Luke's direct use of Psalm 31:5 makes a whole-psalm christological reading plausible."
   },
   "textual_issues" : [],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "high",
      "summary" : "Jesus strongly fits Psalm 31's persecuted-righteous pattern, including a plot against his life. The psalm describes its own speaker's danger and supplies no distinctive forecast of the Gospel conspiracy."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
