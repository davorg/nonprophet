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

Seed-list wording: Hated without a cause
OT reference: Psalms 69:4
Ps.69.4: Those who hate me without cause outnumber the hairs of my head; many are those who would destroy me — my enemies for no reason. Though I did not steal, I must repay.
  Note: See John 15:25
NT reference: John 15:25
John.15.25: But this is to fulfill what is written in their Law: ‘They hated Me without reason.’
  Note: See Psalm 35:19, Psalm 38:19, and Psalm 69:4.

## Additional context selected by the drafting editor

Ps.69.1: Save me, O God, for the waters are up to my neck.
Ps.69.2: I have sunk into the miry depths, where there is no footing; I have drifted into deep waters, where the flood engulfs me.
Ps.69.3: I am weary from my crying; my throat is parched. My eyes fail, looking for my God.
Ps.69.4: Those who hate me without cause outnumber the hairs of my head; many are those who would destroy me — my enemies for no reason. Though I did not steal, I must repay.
  Note: See John 15:25
Ps.69.5: You know my folly, O God, and my guilt is not hidden from You.
Ps.69.6: May those who hope in You not be ashamed through me, O Lord GOD of Hosts; may those who seek You not be dishonored through me, O God of Israel.
Ps.69.7: For I have endured scorn for Your sake, and shame has covered my face.
Ps.69.8: I have become a stranger to my brothers and a foreigner to my mother’s sons,
Ps.69.9: because zeal for Your house has consumed me, and the insults of those who insult You have fallen on me.
  Note: Cited in John 2:17
  Note: Cited in Romans 15:3
Ps.35.19: Let not my enemies gloat over me without cause, nor those who hate me without reason wink in malice.
  Note: See John 15:25.
Ps.38.19: Many are my enemies without cause, and many hate me without reason.
  Note: One DSS manuscript; MT My enemies are vigorous and strong
  Note: See John 15:25
John.2.17: His disciples remembered that it is written: “Zeal for Your house will consume Me.”
  Note: Psalm 69:9
John.15.18: If the world hates you, understand that it hated Me first.
John.15.19: If you were of the world, it would love you as its own. Instead, the world hates you, because you are not of the world, but I have chosen you out of the world.
John.15.20: Remember the word that I spoke to you: ‘No servant is greater than his master.’ If they persecuted Me, they will persecute you as well; if they kept My word, they will keep yours as well.
  Note: John 13:16
John.15.21: But they will treat you like this because of My name, since they do not know the One who sent Me.
John.15.22: If I had not come and spoken to them, they would not be guilty of sin. Now, however, they have no excuse for their sin.
John.15.23: Whoever hates Me hates My Father as well.
John.15.24: If I had not done among them the works that no one else did, they would not be guilty of sin; but now they have seen and hated both Me and My Father.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 69:4’s hatred without cause is claimed to predict opposition to Jesus, paired with John 15:25’s explicit fulfilment quotation.",
      "scope_notes" : "John’s fulfilment claim must be taken seriously, while distinguishing it from evidence that the earlier lament uniquely forecast Jesus. Psalm 35:19, already treated in claim 101, shares the wording; Psalm 69 is a plausible source but not uniquely identifiable. Do not turn John’s opponents into a claim about all Jews.",
      "type" : "nt_rereading"
   },
   "claim_id" : "prophecy-120",
   "context" : {
      "shared_context_id" : "psalm-69",
      "summary" : "Psalm 69 opens as a sufferer’s plea for rescue from unjust enemies and false accusation. Verse 5 also acknowledges folly and guilt. In John 15 Jesus describes hostility despite his words and works and applies Scripture about hatred without reason to that opposition."
   },
   "critical_case" : {
      "reasoning" : [
         "Verse 5’s guilt language complicates treating every line as an unqualified speech by a sinless Jesus, without defeating selective or representative Christian readings.",
         "John’s fulfilment formula establishes Christian reception, while leaving the original lament and later application distinguishable.",
         "The repeated NT pairing in claims 101 and 120 is disclosed rather than presented as two independent fulfilment reports."
      ],
      "source_ids" : [
         "src-ubs-694",
         "src-bsb-v59"
      ],
      "summary" : "The UBS handbook reads v. 4 as a lament about unjust enemies and an accusation of theft, not a verse that explicitly identifies a future Messiah. The same hatred wording occurs in Psalm 35:19. John clearly applies that scriptural pattern to Jesus, but the application is not an independent demonstration that Psalm 69:4 originally specified his opponents."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 69 predict hatred of Jesus? The psalm describes a sufferer hated without cause. John says hatred of Jesus fulfils Scripture about hatred without reason.",
            "body" : "The psalm describes a sufferer hated without cause. John says hatred of Jesus fulfils Scripture about hatred without reason.",
            "heading" : "Did Psalm 69 predict hatred of Jesus?"
         },
         {
            "alt_text" : "John explicitly claims fulfilment Gill reads this psalm as speaking of Christ. John directly applies the hatred language to Jesus, giving Christians more than a loose resemblance.",
            "body" : "Gill reads this psalm as speaking of Christ. John directly applies the hatred language to Jesus, giving Christians more than a loose resemblance.",
            "heading" : "John explicitly claims fulfilment"
         },
         {
            "alt_text" : "The earlier words describe a wider pattern The psalm’s sufferer faces unjust enemies and also admits guilt. Christians explain or selectively apply that voice. Psalm 35 has similar wording. John gives a Christian reading, without independently establishing a specific advance forecast.",
            "body" : "The psalm’s sufferer faces unjust enemies and also admits guilt. Christians explain or selectively apply that voice. Psalm 35 has similar wording. John gives a Christian reading, without independently establishing a specific advance forecast.",
            "heading" : "The earlier words describe a wider pattern"
         }
      ],
      "scripture_excerpt" : "Those who hate me without cause outnumber the hairs of my head;",
      "title" : "Hated without a cause",
      "website" : {
         "christian_case" : "Gill identifies John’s fulfilment quotation with this psalm and reads its unjustly hated sufferer as Christ. John’s explicit appeal to Scripture gives Christians a strong basis for the connection.",
         "critical_case" : "The original lament describes unjust enemies and false accusations; the next verse acknowledges guilt. Gill explains that guilt as carried for others, and selective application remains possible. Similar wording in Psalm 35 also fits John’s quotation. John establishes a Christian application rather than an independently specific forecast.",
         "description" : "Did Psalm 69 predict hatred of Jesus?",
         "summary" : "John explicitly applies hatred without reason to Jesus. Psalm 69 is a plausible source alongside Psalm 35.",
         "verdict" : "John explicitly reads unjust hatred of Jesus as scriptural fulfilment, with Psalm 69:4 among the plausible sources. That is a substantial Christian application of the suffering pattern; the earlier lament does not independently identify Jesus or his opponents as a specific future event.",
         "verdict_label" : "John applies a scriptural suffering pattern"
      }
   },
   "reviews" : [],
   "schema_version" : 1,
   "sources" : [
      {
         "accessed" : "2026-12-22",
         "author" : "John Gill",
         "checked" : true,
         "id" : "src-gill",
         "locator" : "Introduction; Psalm 69:4–5",
         "notes" : "The recorded argument is Gill’s own Christian reading. His proposed historical setting and reports of earlier interpreters are not independently established here; his polemics about Jews are not adopted.",
         "publisher" : "Bible Hub",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "Exposition of the Old Testament (1746–1763)",
         "type" : "commentary",
         "url" : "https://biblehub.com/commentaries/gill/psalms/69.htm"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-694",
         "locator" : "Translation commentary on Psalm 69:4",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/tip_verse/ps-694/"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 69:1–9; Psalms 35:19 and 38:19; John 15:18–25 with note; John 2:17",
         "notes" : "Read directly in the pinned local corpus, including notes. All displayed Scripture is BSB.",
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
         "The NT expressly invokes fulfilment; this is not merely a resemblance noticed by a later list.",
         "The sufferer’s undeserved hatred provides a coherent pattern for the opposition described in John.",
         "Christian interpretation can apply a lament selectively or understand its guilt language representatively; a confession elsewhere is not an automatic refutation of either method."
      ],
      "source_ids" : [
         "src-gill",
         "src-bsb-v59"
      ],
      "summary" : "Gill directly applies the unjust hatred to Jesus and identifies John 15:25 as a citation of this psalm. John explicitly calls the hostility fulfilment, within a Gospel that also applies Psalm 69:9 to Jesus. Gill reads v. 5’s sins as borne on behalf of others, preserving a whole-psalm Christian reading."
   },
   "textual_issues" : [
      {
         "issue" : "BSB’s note at John 15:25 points to Psalms 35:19, 38:19 and 69:4. The short quotation cannot securely identify Psalm 69 as its exclusive source.",
         "significance" : "material",
         "source_ids" : [
            "src-bsb-v59"
         ]
      }
   ],
   "verdict" : {
      "category" : "retrospective_rereading",
      "confidence" : "medium",
      "summary" : "John explicitly reads unjust hatred of Jesus as scriptural fulfilment, with Psalm 69:4 among the plausible sources. That is a substantial Christian application of the suffering pattern; the earlier lament does not independently identify Jesus or his opponents as a specific future event."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
