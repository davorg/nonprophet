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

Seed-list wording: Betrayed by a friend, not an enemy
OT reference: Psalms 55:12-14
Ps.55.12: For it is not an enemy who insults me; that I could endure. It is not a foe who rises against me; from him I could hide.
Ps.55.13: But it is you, a man like myself, my companion and close friend.
Ps.55.14: We shared sweet fellowship together; we walked with the crowd into the house of God.
NT reference: John 13:18
John.13.18: I am not speaking about all of you; I know whom I have chosen. But this is to fulfill the Scripture: ‘The one who shares My bread has lifted up his heel against Me.’
  Note: Psalm 41:9

## Additional context selected by the drafting editor

Ps.55.1: Listen to my prayer, O God, and do not ignore my plea.
  Note: Maskil is probably a musical or liturgical term; used for Psalms 32, 42, 44–45, 52–55, 74, 78, 88–89, and 142.
Ps.55.2: Attend to me and answer me. I am restless in my complaint, and distraught
Ps.55.3: at the voice of the enemy, at the pressure of the wicked. For they bring down disaster upon me and resent me in their anger.
Ps.55.4: My heart pounds within me, and the terrors of death assail me.
Ps.55.5: Fear and trembling grip me, and horror has overwhelmed me.
Ps.55.6: I said, “Oh, that I had wings like a dove! I would fly away and find rest.
Ps.55.7: How far away I would flee! In the wilderness I would remain. Selah
Ps.55.8: I would hurry to my shelter, far from this raging tempest.”
Ps.55.9: O Lord, confuse and confound their speech, for I see violence and strife in the city.
Ps.55.10: Day and night they encircle the walls, while malice and trouble lie within.
Ps.55.11: Destruction is within; oppression and deceit never leave the streets.
Ps.55.12: For it is not an enemy who insults me; that I could endure. It is not a foe who rises against me; from him I could hide.
Ps.55.13: But it is you, a man like myself, my companion and close friend.
Ps.55.14: We shared sweet fellowship together; we walked with the crowd into the house of God.
Ps.55.15: Let death seize them by surprise; let them go down to Sheol alive, for evil is with them in their homes.
Ps.55.16: But I call to God, and the LORD saves me.
Ps.55.17: Morning, noon, and night, I cry out in distress, and He hears my voice.
Ps.55.18: He redeems my soul in peace from the battle waged against me, even though many oppose me.
Ps.55.19: God will hear and humiliate them — the One enthroned for the ages — Selah because they do not change and they have no fear of God.
Ps.55.20: My companion attacks his friends; he violates his covenant.
Ps.55.21: His speech is smooth as butter, but war is in his heart. His words are softer than oil, yet they are swords unsheathed.
Ps.55.22: Cast your burden upon the LORD and He will sustain you; He will never let the righteous be shaken.
Ps.55.23: But You, O God, will bring them down to the Pit of destruction; men of bloodshed and deceit will not live out half their days. But I will trust in You.
Ps.41.9: Even my close friend whom I trusted, the one who shared my bread, has lifted up his heel against me.
  Note: Cited in John 13:18
John.13.19: I am telling you now before it happens, so that when it comes to pass, you will believe that I am He.
John.13.20: Truly, truly, I tell you, whoever receives the one I send receives Me, and whoever receives Me receives the One who sent Me.”
John.13.21: After Jesus had said this, He became troubled in spirit and testified, “Truly, truly, I tell you, one of you will betray Me.”
John.13.22: The disciples looked at one another, perplexed as to which of them He meant.
John.13.23: One of His disciples, the one whom Jesus loved, was reclining at His side.
  Note: Greek was reclining in the bosom of Jesus
John.13.24: So Simon Peter motioned to him to ask Jesus which one He was talking about.
John.13.25: Leaning back against Jesus, he asked, “Lord, who is it?”
John.13.26: Jesus answered, “It is the one to whom I give this morsel after I have dipped it.” Then He dipped the morsel and gave it to Judas son of Simon Iscariot.
John.13.27: And when Judas had taken the morsel, Satan entered into him. Then Jesus said to Judas, “What you are about to do, do quickly.”
John.13.28: But no one at the table knew why Jesus had said this to him.
John.13.29: Since Judas kept the money bag, some thought that Jesus was telling him to buy what was needed for the feast, or to give something to the poor.
John.13.30: As soon as he had received the morsel, Judas went out into the night.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 55:12–14’s betrayal by an intimate companion is presented as anticipating Judas’s betrayal of Jesus, with John 13:18 offered as fulfilment.",
      "scope_notes" : "The inherited claim concerns friend-betrayal, not an assertion that Jesus had no enemies. Separate that recognizable pattern from the identity of John’s quotation. Ahithophel is Gill’s proposed setting, not a name supplied by the psalm. Claim 110 treats the directly quoted Psalm 41:9. Confidence concerns the textual pairing, not the possibility of divine intention.",
      "type" : "later_christian_typology"
   },
   "claim_id" : "prophecy-116",
   "context" : {
      "shared_context_id" : "psalm-55",
      "summary" : "Psalm 55 is a prayer amid threats and city violence. The sufferer addresses a former companion with whom he shared worship; vv. 20–21 describe broken friendship and deceit. John 13 presents Jesus at supper identifying betrayal by one of those sharing his bread."
   },
   "critical_case" : {
      "reasoning" : [
         "The poem describes a shared past and present betrayal without introducing a future messianic event.",
         "Changing the quotation’s source would erase a real distinction between two related psalms.",
         "The lack of a direct citation limits the claim of this particular fulfilment; it does not disprove broader Christian typology."
      ],
      "source_ids" : [
         "src-ubs-5512-5513",
         "src-bsb-v59"
      ],
      "summary" : "The UBS handbook reads these verses as the speaker’s distress at a former friend’s hostility. John 13:18 quotes Psalm 41:9, as the BSB note identifies, rather than Psalm 55. The companion pattern is real, but the cited quotation does not establish Psalm 55 as a specific advance forecast."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 55 predict Judas’s betrayal? A sufferer says the betrayal hurts because it comes from a close companion. Christians connect that friendship with Jesus and Judas.",
            "body" : "A sufferer says the betrayal hurts because it comes from a close companion. Christians connect that friendship with Jesus and Judas.",
            "heading" : "Did Psalm 55 predict Judas’s betrayal?"
         },
         {
            "alt_text" : "The trusted companion fits Judas Gill reads the friend as a pattern of Judas. Jesus shared meals and teaching with the disciple who betrayed him.",
            "body" : "Gill reads the friend as a pattern of Judas. Jesus shared meals and teaching with the disciple who betrayed him.",
            "heading" : "The trusted companion fits Judas"
         },
         {
            "alt_text" : "John quotes a different psalm John’s bread-and-heel quotation comes from Psalm 41. Psalm 55 offers a related betrayal pattern, but John does not establish it as a specific prediction of Judas.",
            "body" : "John’s bread-and-heel quotation comes from Psalm 41. Psalm 55 offers a related betrayal pattern, but John does not establish it as a specific prediction of Judas.",
            "heading" : "John quotes a different psalm"
         }
      ],
      "scripture_excerpt" : "But it is you, a man like myself, my companion and close friend.",
      "title" : "Betrayed by a close companion",
      "website" : {
         "christian_case" : "Gill reads the trusted companion as a pattern of Judas, who shared Jesus’s company, teaching and meals. John’s supper scene gives the broader betrayal theme an explicit scriptural setting.",
         "critical_case" : "The psalm describes the speaker’s own broken friendship. John 13:18 quotes Psalm 41:9, not Psalm 55. The resemblance supports a Christian pattern but does not by itself establish this psalm as a specific forecast.",
         "description" : "Did Psalm 55 predict Judas’s betrayal?",
         "summary" : "Psalm 55 describes betrayal by a worship companion. John’s fulfilment quotation comes from Psalm 41.",
         "verdict" : "Gill documents a coherent Christian pattern of betrayal by a close companion. John’s explicit quotation is from Psalm 41:9, so it does not establish Psalm 55:12–14 as a specific prediction of Judas.",
         "verdict_label" : "A betrayal pattern, with a different quotation"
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
         "locator" : "Introduction and Psalm 55:12–14",
         "notes" : "The recorded argument is Gill’s own Christian reading. His proposed historical setting and reports of earlier interpreters are not independently established here; his polemics about Jews are not adopted.",
         "publisher" : "Bible Hub",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "Exposition of the Old Testament (1746–1763)",
         "type" : "commentary",
         "url" : "https://biblehub.com/commentaries/gill/psalms/55.htm"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-5512-5513",
         "locator" : "Translation commentary on Psalm 55:12–13",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/tip_verse/ps-5512/"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 55; Psalm 41:9; John 13:18–30",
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
         "Gill explicitly applies vv. 12–14 to Jesus and Judas rather than leaving the connection to an anonymous list.",
         "John portrays betrayal by a chosen companion and uses scriptural fulfilment language; this supports a broader Davidic betrayal pattern.",
         "A Christian reading can recognize a pattern without requiring this psalm to name Judas or John to quote every relevant text."
      ],
      "source_ids" : [
         "src-gill",
         "src-bsb-v59"
      ],
      "summary" : "Gill connects the psalm’s trusted companion with Ahithophel and reads him as a pattern fulfilled by Judas. Shared meals, religious fellowship and privileged access make betrayal from within a meaningful correspondence with Jesus and his disciple."
   },
   "textual_issues" : [
      {
         "issue" : "John 13:18’s bread-and-heel quotation comes from Psalm 41:9; Psalm 55 supplies a related companion-betrayal theme.",
         "significance" : "material",
         "source_ids" : [
            "src-bsb-v59"
         ]
      }
   ],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "medium",
      "summary" : "Gill documents a coherent Christian pattern of betrayal by a close companion. John’s explicit quotation is from Psalm 41:9, so it does not establish Psalm 55:12–14 as a specific prediction of Judas."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.
