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

Seed-list wording: His friends stood afar off
OT reference: Psalms 38:11
Ps.38.11: My beloved and friends shun my disease, and my kinsmen stand at a distance.
NT reference: Luke 23:49
Luke.23.49: But all those who knew Jesus, including the women who had followed Him from Galilee, stood at a distance watching these things.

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
Luke.23.47: When the centurion saw what had happened, he gave glory to God, saying, “Surely this was a righteous man.”
  Note: Or an innocent man
Luke.23.48: And when all the people who had gathered for this spectacle saw what had happened, they returned home beating their breasts.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 38:11 is connected with Jesus’s acquaintances and the women watching his crucifixion from a distance in Luke 23:49.",
      "scope_notes" : "Assess the spatial and relational correspondence without assuming that Luke says these followers deserted Jesus or avoided disease.",
      "type" : "nt_typology"
   },
   "claim_id" : "prophecy-102",
   "context" : {
      "shared_context_id" : "psalms-35-38",
      "summary" : "Psalm 38 combines illness, confession of personal sin, distant companions and hostile opponents. Luke 23:49 describes Jesus’s acquaintances and women from Galilee remaining at a distance and watching his death."
   },
   "critical_case" : {
      "reasoning" : [
         "Matching location does not prove matching motives.",
         "The original lament is not explicitly a prediction of a future execution.",
         "The speaker’s confession makes a complete biographical identification with the sinless Jesus difficult, while leaving selective typology possible."
      ],
      "source_ids" : [
         "src-ubs-38-11",
         "src-ubs-38-18-19",
         "src-davis",
         "src-bsb-v59"
      ],
      "summary" : "The psalm’s friends avoid an afflicted speaker who also confesses his own sin. Luke does not say that disease, disgust or rejection explains the distance; the followers remain present as observers. A possible deliberate echo supports a Christian portrayal through Scripture, but does not establish that the psalm forecast this crucifixion scene."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 38 predict distant friends? The psalmist’s friends keep their distance. Luke says people who knew Jesus, including women from Galilee, watched his crucifixion from far away.",
            "body" : "The psalmist’s friends keep their distance. Luke says people who knew Jesus, including women from Galilee, watched his crucifixion from far away.",
            "heading" : "Did Psalm 38 predict distant friends?"
         },
         {
            "alt_text" : "The scene may echo the psalm Both passages place people close to the sufferer at a distance. Christians have long connected these scenes.",
            "body" : "Both passages place people close to the sufferer at a distance. Christians have long connected these scenes.",
            "heading" : "The scene may echo the psalm"
         },
         {
            "alt_text" : "Distance need not mean rejection The psalm describes avoidance of an afflicted person. Luke’s followers remain and watch. The link is plausible, but the psalm does not identify this event in advance.",
            "body" : "The psalm describes avoidance of an afflicted person. Luke’s followers remain and watch. The link is plausible, but the psalm does not identify this event in advance.",
            "heading" : "Distance need not mean rejection"
         }
      ],
      "scripture_excerpt" : "My beloved and friends shun my disease, and my kinsmen stand at a distance.",
      "title" : "Friends standing at a distance",
      "website" : {
         "christian_case" : "Spurgeon connects the distant companions with the witnesses at Jesus’s cross. Scholar Kendall A. Davis also identifies Luke’s scene as an echo of Psalm 38:11.",
         "critical_case" : "The psalm describes friends avoiding an afflicted person who confesses his own sin. Luke says Jesus’s followers stood watching; it gives no motive for their distance. The resemblance can shape the story without proving an advance prediction.",
         "description" : "Did Psalm 38 predict Jesus’s friends standing far away?",
         "summary" : "The scene may echo the psalm, but Luke’s watching followers need not be rejecting Jesus.",
         "verdict" : "Luke’s scene plausibly echoes the psalm’s distant companions. The literary and Christian connection survives, but neither shared motives nor an advance prediction of this scene is established.",
         "verdict_label" : "A plausible scriptural pattern"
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
         "locator" : "Exposition of vv. 11 and 18",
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
         "id" : "src-ubs-38-11",
         "locator" : "Commentary on Psalm 38:11",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-3811/"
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
         "author" : "Kendall A. Davis",
         "checked" : true,
         "id" : "src-davis",
         "locator" : "pp. 98–99, especially p. 99 (PDF p. 109)",
         "notes" : "Identifies Luke 23:49 as an echo of Psalm 38:11; used for this limited literary observation.",
         "publisher" : "University of Edinburgh",
         "stance" : "background",
         "tier" : 1,
         "title" : "Jesus and the Anointing of God: Messianic Christology According to Luke and Acts (PhD thesis, 2025)",
         "type" : "other",
         "url" : "https://era.ed.ac.uk/server/api/core/bitstreams/08386d1d-15f9-4081-8f66-9c307557dd6f/content"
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
         "People close to the sufferer stand at a distance in both passages.",
         "Davis explicitly identifies the Lukan verse as an echo of Psalm 38:11.",
         "Christians can recognize a pattern in selected features without transferring every detail of the psalm to Jesus."
      ],
      "source_ids" : [
         "src-spurgeon",
         "src-davis",
         "src-bsb-v59"
      ],
      "summary" : "Spurgeon explicitly compares the distant friends of Psalm 38:11 with the people watching Jesus’s cross. Kendall A. Davis identifies Luke 23:49 as an echo of the verse within Luke’s wider scriptural portrayal of Jesus’s suffering. The combination of acquaintances, distance and suffering gives the connection more substance than a generic similarity."
   },
   "textual_issues" : [
      {
         "issue" : "BSB renders the affliction as disease; the UBS handbook records broader renderings such as affliction and sickness. The distant people are variously rendered kinsmen or neighbors. Neither choice establishes why Luke’s followers stand at a distance.",
         "significance" : "minor",
         "source_ids" : [
            "src-ubs-38-11",
            "src-bsb-v59"
         ]
      }
   ],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "medium",
      "summary" : "Luke’s scene plausibly echoes the psalm’s distant companions. The literary and Christian connection survives, but neither shared motives nor an advance prediction of this scene is established."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
