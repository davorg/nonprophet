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

Seed-list wording: Zealous for the Lord’s House
OT reference: Psalms 69:9
Ps.69.9: because zeal for Your house has consumed me, and the insults of those who insult You have fallen on me.
  Note: Cited in John 2:17
  Note: Cited in Romans 15:3
NT reference: John 2:17
John.2.17: His disciples remembered that it is written: “Zeal for Your house will consume Me.”
  Note: Psalm 69:9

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
Ps.69.10: I wept and fasted, but it brought me reproach.
Ps.69.11: I made sackcloth my clothing, and I was sport to them.
Ps.69.12: Those who sit at the gate mock me, and I am the song of drunkards.
John.2.13: When the Jewish Passover was near, Jesus went up to Jerusalem.
John.2.14: In the temple courts He found men selling cattle, sheep, and doves, and money changers seated at their tables.
  Note: Literally the temple; also in verse 15
John.2.15: So He made a whip out of cords and drove all from the temple courts, both sheep and cattle. He poured out the coins of the money changers and overturned their tables.
John.2.16: To those selling doves He said, “Get these out of here! How dare you turn My Father’s house into a marketplace!”
John.2.17: His disciples remembered that it is written: “Zeal for Your house will consume Me.”
  Note: Psalm 69:9
John.2.18: On account of this, the Jews demanded, “What sign can You show us to prove Your authority to do these things?”
John.2.19: Jesus answered, “Destroy this temple, and in three days I will raise it up again.”
John.2.20: “This temple took forty-six years to build,” the Jews replied, “and You are going to raise it up in three days?”
John.2.21: But Jesus was speaking about the temple of His body.
John.2.22: After He was raised from the dead, His disciples remembered that He had said this. Then they believed the Scripture and the word that Jesus had spoken.
Rom.15.1: We who are strong ought to bear with the shortcomings of the weak and not to please ourselves.
Rom.15.2: Each of us should please his neighbor for his good, to build him up.
Rom.15.3: For even Christ did not please Himself, but as it is written: “The insults of those who insult You have fallen on Me.”
  Note: Psalm 69:9
Rom.15.4: For everything that was written in the past was written for our instruction, so that through endurance and the encouragement of the Scriptures, we might have hope.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 69:9’s consuming zeal for God’s house is claimed to anticipate Jesus’s temple action, paired with John 2:17’s explicit scriptural quotation.",
      "scope_notes" : "The Christian connection is explicit and must not be reduced to accidental resemblance. Distinguish zeal’s present cost in the lament from John’s future wording and possible reference to Jesus’s death. A tense change does not by itself refute prophecy or establish deception; the verdict concerns original predictive specificity, not all theological fulfilment.",
      "type" : "nt_rereading"
   },
   "claim_id" : "prophecy-122",
   "context" : {
      "shared_context_id" : "psalm-69",
      "summary" : "The psalm links estrangement and reproach with devotion to God’s house. John’s temple scene presents Jesus driving out trade and defending his Father’s house; the disciples recall the zeal verse. The following exchange interprets the temple as his body and looks toward death and resurrection."
   },
   "critical_case" : {
      "reasoning" : [
         "The NT quotation establishes Christian reception; it does not by itself decide whether the earlier wording independently predicted this temple scene.",
         "The past/future difference exists beyond English translation, as Koester’s note 18 discusses for Hebrew and Greek forms.",
         "John 2:22 explicitly dates remembrance of the body-temple saying after the resurrection; the precise timing of the recollection in v. 17 is less explicit and should not be asserted as certain."
      ],
      "source_ids" : [
         "src-ubs-699",
         "src-koester",
         "src-bsb-v59"
      ],
      "summary" : "The UBS handbook reads the psalm as the speaker’s costly devotion to the temple. John applies those words to Jesus and uses will consume rather than has consumed. Koester treats this as interpretation through Jesus’s death, not simply an unchanged forecast read off the earlier line."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 69 predict Jesus’s temple action? The psalm describes costly devotion to God’s house. John directly quotes it when Jesus challenges trade in the temple.",
            "body" : "The psalm describes costly devotion to God’s house. John directly quotes it when Jesus challenges trade in the temple.",
            "heading" : "Did Psalm 69 predict Jesus’s temple action?"
         },
         {
            "alt_text" : "John makes the connection explicit Gill reads the temple action as the verse’s accomplishment. The surrounding story also points toward Jesus’s death and resurrection.",
            "body" : "Gill reads the temple action as the verse’s accomplishment. The surrounding story also points toward Jesus’s death and resurrection.",
            "heading" : "John makes the connection explicit"
         },
         {
            "alt_text" : "John gives the words a new setting Has consumed becomes will consume. John reads the devoted sufferer’s words through Jesus’s story. The connection is deliberate, but the earlier lament does not independently specify this temple scene.",
            "body" : "Has consumed becomes will consume. John reads the devoted sufferer’s words through Jesus’s story. The connection is deliberate, but the earlier lament does not independently specify this temple scene.",
            "heading" : "John gives the words a new setting"
         }
      ],
      "scripture_excerpt" : "because zeal for Your house has consumed me,",
      "title" : "Zeal for God’s house",
      "website" : {
         "christian_case" : "Gill identifies Jesus’s temple action as the verse’s accomplishment. The house, devotion and suffering connect the scenes, while John’s surrounding words point toward the destruction and raising of Jesus’s body.",
         "critical_case" : "The psalm describes devotion that has consumed its speaker; John says it will consume Jesus. This explicit Christian application gives the words a new setting. It does not independently establish that the earlier lament specifically predicted Jesus’s temple action.",
         "description" : "Did Psalm 69 predict Jesus’s zeal for the temple?",
         "summary" : "John directly quotes the zeal verse when Jesus challenges temple trade, using future wording within a story that points toward his death.",
         "verdict" : "John explicitly applies Psalm 69’s consuming zeal to Jesus, within a scene pointing toward his death and resurrection. The psalm’s original lament does not independently specify that event; John’s future wording expresses a Christian reading that can carry theological fulfilment without establishing a specific advance forecast.",
         "verdict_label" : "John deliberately applies the zeal verse"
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
         "locator" : "Psalm 69:9",
         "notes" : "Gill directly reads the speaker as Christ. His polemics about Jewish people and unverified historical or medical assertions are not adopted.",
         "publisher" : "Bible Hub",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "Exposition of the Old Testament (1746–1763)",
         "type" : "commentary",
         "url" : "https://biblehub.com/commentaries/gill/psalms/69.htm"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "Craig R. Koester",
         "checked" : true,
         "id" : "src-koester",
         "locator" : "Printed pp. 146–147, especially p. 147 and notes 17–18 (PDF pp. 148–149)",
         "notes" : "Read the temple/zeal discussion and notes directly. Koester interprets the quotation through the cross and post-resurrection reflection; the precise time of the remembrance in John 2:17 is interpretive, not expressly dated there.",
         "publisher" : "In Singing the Songs of the Lord in Foreign Lands, ed. Kenneth Mtata, Karl-Wilhelm Niebuhr and Miriam Rose; Evangelische Verlagsanstalt / Lutheran World Federation (2014)",
         "stance" : "background",
         "tier" : 1,
         "title" : "Interpretation of the Psalms in the New Testament: Witness to Christ and the Human Condition",
         "type" : "monograph",
         "url" : "https://2017.lutheranworld.org/sites/default/files/documents/LWF-DTPW-DOC_59_Psalms.pdf"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-699",
         "locator" : "Psalm 69:9",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-699/"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 69:7–12; John 2:13–22 and notes; Romans 15:1–4",
         "notes" : "Read in the pinned local corpus with its notes. All displayed Scripture is BSB.",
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
         "John 2:17 expressly cites Scripture, and BSB identifies Psalm 69:9.",
         "The house, devotion and cost of that devotion provide connected details, not merely a shared emotional state.",
         "Romans 15:3 also applies the verse’s second half to Christ, supporting a wider early Christian use of this same line."
      ],
      "source_ids" : [
         "src-gill",
         "src-koester",
         "src-bsb-v59"
      ],
      "summary" : "Gill explicitly identifies the temple action as the accomplishment of this verse. Koester explains how John’s quotation links Jesus’s devotion to God with the death foreshadowed by the temple of his body. This is a deliberate Christian interpretation of the devoted sufferer."
   },
   "textual_issues" : [
      {
         "issue" : "BSB’s Psalm 69:9 says has consumed and John 2:17 says will consume. Koester p. 147, note 18, confirms the contrast with the psalm’s Hebrew and Greek past forms. BSB’s cross-reference identifies the citation but does not explain its tense.",
         "significance" : "material",
         "source_ids" : [
            "src-koester",
            "src-bsb-v59"
         ]
      }
   ],
   "verdict" : {
      "category" : "retrospective_rereading",
      "confidence" : "medium",
      "summary" : "John explicitly applies Psalm 69’s consuming zeal to Jesus, within a scene pointing toward his death and resurrection. The psalm’s original lament does not independently specify that event; John’s future wording expresses a Christian reading that can carry theological fulfilment without establishing a specific advance forecast."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.

## Selected source verification

Koester, printed p. 147: “the cleansing of the temple foreshadows the crucifixion.” Note 18: “Both Hebrew and Greek forms of the Psalm use past tense forms of the verb”. The exact remembrance time in John 2:17 is Koester’s argument, not an expressly dated clause in that verse.
