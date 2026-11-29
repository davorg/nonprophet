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

Seed-list wording: False witnesses rose up against Him
OT reference: Psalms 35:11
Ps.35.11: Hostile witnesses come forward; they make charges I know nothing about.
NT reference: Matthew 26:59
Matt.26.59: Now the chief priests and the whole Sanhedrin were seeking false testimony against Jesus in order to put Him to death.
  Note: Or the whole Council

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 35:11 predicted that false witnesses would testify against Jesus, fulfilled in Matthew 26:59.",
      "scope_notes" : "Psalm 35 describes hostile or violent witnesses making unknown charges. Matthew says the council sought false testimony and then reports witnesses whose accounts did not agree.",
      "type" : "righteous_sufferer_typology"
   },
   "claim_id" : "prophecy-100",
   "context" : {
      "shared_context_id" : "psalms-31-35",
      "summary" : "Psalm 35's speaker asks God to defend him from enemies, including hostile witnesses who accuse him falsely. Matthew depicts leaders seeking false testimony to justify Jesus's death and witnesses misrepresenting his temple saying."
   },
   "critical_case" : {
      "reasoning" : [
         "The verse is present complaint rather than future announcement.",
         "False witnesses are a recurring legal motif.",
         "No distinctive quotation connects Matthew to this psalm."
      ],
      "source_ids" : [
         "src-ubs-ps35",
         "src-saet-trial",
         "src-bsb-v59"
      ],
      "summary" : "Psalm 35 reports the speaker's own legal persecution and does not identify a future Messiah. False testimony is a recurring biblical and human injustice, including Naboth's case in 1 Kings 21. Matthew never cites Psalm 35, so the parallel supports typology without establishing prediction."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "body" : "The psalmist faces hostile witnesses and unknown charges. Matthew says leaders sought false testimony against Jesus.",
            "heading" : "Did Psalm 35 predict false witnesses?"
         },
         {
            "body" : "Both scenes show an innocent sufferer targeted through dishonest evidence. Jesus fits the psalm naturally.",
            "heading" : "The courtroom pattern is close"
         },
         {
            "body" : "False witnesses appear in other biblical trials too. Matthew never quotes Psalm 35 or calls the hearing its fulfilment.",
            "heading" : "But the injustice is recurring"
         }
      ],
      "scripture_excerpt" : "Hostile witnesses come forward; they make charges I know nothing about.",
      "title" : "Hostile witnesses come forward",
      "website" : {
         "christian_case" : "Psalm 35 portrays an innocent sufferer facing hostile testimony. Matthew gives Jesus the same legal injustice when the council seeks false evidence to put him to death.",
         "critical_case" : "The psalm describes its own speaker's case and never identifies a future Messiah. False witnesses appear elsewhere in Scripture, and Matthew does not cite this verse.",
         "description" : "Did Psalm 35 predict false witnesses against Jesus?",
         "summary" : "The courtroom parallel is close, but false accusation is a recurring righteous-sufferer pattern.",
         "verdict" : "Jesus strongly embodies Psalm 35's falsely accused righteous sufferer. The verse does not uniquely predict his hearing before the council.",
         "verdict_label" : "Close pattern, not forecast"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-11-29",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-ps35",
         "locator" : "Psalm 35:11–12",
         "notes" : "Explains the hostile/false witness phrase and legal accusation.",
         "publisher" : "United Bible Societies",
         "stance" : "both",
         "tier" : 2,
         "title" : "A Handbook on Psalms",
         "type" : "translator_handbook",
         "url" : "https://tips.translation.bible/tip_source/bratcher-reyburn-ubs-helps-for-translators-1991/page/156/"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "Helen K. Bond",
         "checked" : true,
         "id" : "src-saet-trial",
         "locator" : "Matthew's Jewish hearing and Gospel trial narratives",
         "notes" : "Provides historical and literary context for Matthew's proceeding.",
         "publisher" : "St Andrews Encyclopaedia of Theology",
         "stance" : "both",
         "tier" : 2,
         "title" : "The Trial and Death of Jesus",
         "type" : "academic_reference",
         "url" : "https://www.saet.ac.uk/Christianity/TrialandDeathofJesus"
      },
      {
         "accessed" : "2026-11-29",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 35:1–18; 1 Kings 21:8–13; Matthew 26:57–68; Mark 14:55–59",
         "notes" : "Witness language and narrative contexts checked locally.",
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
         "Both scenes involve hostile courtroom testimony.",
         "The accused sufferer is presented as innocent of the charges.",
         "The specific witness motif is narrower than a generic claim of persecution."
      ],
      "source_ids" : [
         "src-ubs-ps35",
         "src-saet-trial",
         "src-bsb-v59"
      ],
      "summary" : "The correspondence is close in role, injustice and legal setting: hostile witnesses make false charges against an innocent sufferer. Matthew's passion repeatedly portrays Jesus through righteous-sufferer scripture, making Psalm 35 a natural component of that pattern."
   },
   "textual_issues" : [
      {
         "issue" : "The Hebrew phrase can be rendered ‘hostile witnesses,’ ‘violent witnesses’ or ‘false witnesses.’",
         "significance" : "Every rendering supports malicious accusation, but only some reproduce Matthew's exact adjective ‘false.’"
      }
   ],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "high",
      "summary" : "Jesus closely fits Psalm 35's falsely accused righteous sufferer. The recurring legal motif, original first-person complaint and lack of citation make it a pattern rather than a specific forecast."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
