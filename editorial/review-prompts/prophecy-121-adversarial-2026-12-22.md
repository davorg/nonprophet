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

Seed-list wording: A stranger to own brethren
OT reference: Psalms 69:8
Ps.69.8: I have become a stranger to my brothers and a foreigner to my mother’s sons,
NT reference: John 1:11
John.1.11: He came to His own, and His own did not receive Him.
NT reference: John 7:5
John.7.5: For even His own brothers did not believe in Him.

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
John.1.9: The true Light, who gives light to everyone, was coming into the world.
John.1.10: He was in the world, and though the world was made through Him, the world did not recognize Him.
John.1.11: He came to His own, and His own did not receive Him.
John.1.12: But to all who did receive Him, to those who believed in His name, He gave the right to become children of God —
John.1.13: children born not of blood, nor of the desire or will of man, but born of God.
John.7.1: After this, Jesus traveled throughout Galilee. He did not want to travel in Judea, because the Jews there were trying to kill Him.
John.7.2: However, the Jewish Feast of Tabernacles was near.
  Note: That is, Sukkot, the autumn feast of pilgrimage to Jerusalem; also translated as the Feast of Booths or the Feast of Shelters and originally called the Feast of Ingathering(see Exodus 23:16 and Exodus 34:22).
John.7.3: So Jesus’ brothers said to Him, “Leave here and go to Judea, so that Your disciples there may see the works You are doing.
John.7.4: For no one who wants to be known publicly acts in secret. Since You are doing these things, show Yourself to the world.”
John.7.5: For even His own brothers did not believe in Him.
John.7.6: Therefore Jesus told them, “Although your time is always at hand, My time has not yet come.
John.7.7: The world cannot hate you, but it hates Me, because I testify that its works are evil.
John.7.8: Go up to the feast on your own. I am not going up to this feast, because My time has not yet come.”
  Note: NE, WH, BYZ, and TR I am not yet
John.7.9: Having said this, Jesus remained in Galilee.
John.7.10: But after His brothers had gone up to the feast, He also went — not publicly, but in secret.
John.2.17: His disciples remembered that it is written: “Zeal for Your house will consume Me.”
  Note: Psalm 69:9
Acts.1.14: With one accord they all continued in prayer, along with the women and Mary the mother of Jesus, and with His brothers.

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "Psalm 69:8’s estrangement from brothers and mother’s sons is claimed to anticipate Jesus’s rejection by his own people and unbelief among his brothers, paired with John 1:11 and 7:5.",
      "scope_notes" : "Distinguish rejection by one’s people from unbelief within one’s family. Neither NT verse explicitly quotes Psalm 69:8. The assessment concerns a specific advance forecast, not whether Christians can see an intended pattern. Do not infer permanent family unbelief or universal rejection by all Jewish people.",
      "type" : "later_christian_typology"
   },
   "claim_id" : "prophecy-121",
   "context" : {
      "shared_context_id" : "psalm-69",
      "summary" : "The psalmist endures shame for God’s sake and estrangement linked to devotion to God’s house. John’s prologue speaks of non-reception among his own, followed by those who do receive him. John 7 describes unbelief among Jesus’s brothers during his ministry; Acts 1:14 later places his brothers among those praying with the disciples."
   },
   "critical_case" : {
      "reasoning" : [
         "John 1:12 immediately qualifies non-reception by speaking of people who did receive Jesus.",
         "Acts 1:14 prevents treating John 7:5 as a permanent verdict on his brothers.",
         "The surrounding psalm’s confession of guilt complicates a simple whole-psalm identification, but Christians may interpret it representatively or apply the estrangement selectively."
      ],
      "source_ids" : [
         "src-ubs-697-698",
         "src-bsb-v59"
      ],
      "summary" : "The UBS handbook reads the parallel lines as estrangement from fellow Israelites intensifying to blood relatives. The poem gives a sufferer’s experience of religious devotion and alienation without identifying Jesus or his family. John supplies a meaningful later correspondence but no explicit citation of this verse."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 69 predict rejection by Jesus’s brothers? The psalm’s sufferer feels like a stranger to his own family. John says Jesus’s brothers did not believe in him during his ministry.",
            "body" : "The psalm’s sufferer feels like a stranger to his own family. John says Jesus’s brothers did not believe in him during his ministry.",
            "heading" : "Did Psalm 69 predict rejection by Jesus’s brothers?"
         },
         {
            "alt_text" : "Christians connect the family rejection Gill reads the psalm as anticipating Jesus’s rejection by his own people and brothers. John also applies the nearby zeal verse to Jesus.",
            "body" : "Gill reads the psalm as anticipating Jesus’s rejection by his own people and brothers. John also applies the nearby zeal verse to Jesus.",
            "heading" : "Christians connect the family rejection"
         },
         {
            "alt_text" : "The resemblance needs a Christian interpretation Neither cited verse quotes this line from the psalm. John describes family unbelief at that time, while Acts later includes Jesus’s brothers in prayer. A coherent pattern survives; a specific advance forecast is not established.",
            "body" : "Neither cited verse quotes this line from the psalm. John describes family unbelief at that time, while Acts later includes Jesus’s brothers in prayer. A coherent pattern survives; a specific advance forecast is not established.",
            "heading" : "The resemblance needs a Christian interpretation"
         }
      ],
      "scripture_excerpt" : "I have become a stranger to my brothers and a foreigner to my mother’s sons,",
      "title" : "A stranger to his own brothers",
      "website" : {
         "christian_case" : "Gill reads the psalm’s estrangement in Jesus’s rejection by his own people and the unbelief of his brothers. John’s use of the next verse about zeal strengthens the wider Christian reading.",
         "critical_case" : "The psalm describes the sufferer’s own alienation; neither cited NT verse quotes it. John distinguishes those who do receive Jesus, and Acts later places his brothers among praying believers. A family resemblance survives without establishing this as a specific advance forecast.",
         "description" : "Did Psalm 69 predict rejection by Jesus’s brothers?",
         "summary" : "John describes rejection by Jesus’s own people and unbelief among his brothers, offering two related but distinct comparisons with the psalm.",
         "verdict" : "Gill documents a coherent Christian pattern of estrangement, with John 7:5 providing a close family parallel. Neither cited NT verse identifies Psalm 69:8 as its source or independently establishes a specific advance forecast of Jesus’s rejection; theological fulfilment remains possible.",
         "verdict_label" : "A Christian pattern of family estrangement"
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
         "locator" : "Introduction; Psalm 69:5 and 8",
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
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-697-698",
         "locator" : "Psalm 69:7–8",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-697-698/"
      },
      {
         "accessed" : "2026-12-22",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalm 69:1–12; John 1:9–13; 2:17; 7:1–10; Acts 1:14",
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
         "John 7:5 supplies an unusually close family comparison rather than only a generic example of opposition.",
         "John 1:11 supplies the broader own-people theme; these two scopes should not be collapsed.",
         "Gill directly cites John 7:5 in expounding Psalm 69:8, so the comparison has documented interpretive support."
      ],
      "source_ids" : [
         "src-gill",
         "src-bsb-v59"
      ],
      "summary" : "Gill reads both the rejection by Jesus’s own people and unbelief among his brothers as fulfilling the psalm’s estrangement. Its nearby zeal verse is directly applied to Jesus in John 2:17, giving this reading a wider Christian context within the same lament."
   },
   "textual_issues" : [],
   "verdict" : {
      "category" : "plausible_typology_not_prediction",
      "confidence" : "medium",
      "summary" : "Gill documents a coherent Christian pattern of estrangement, with John 7:5 providing a close family parallel. Neither cited NT verse identifies Psalm 69:8 as its source or independently establishes a specific advance forecast of Jesus’s rejection; theological fulfilment remains possible."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.

## Selected source verification

Gill, Psalm 69:8, directly cites John 7:5 in his explanation of estrangement from Jesus’s own people and close relatives. This attribution was checked against the opened commentary, not inferred from the seed list.
