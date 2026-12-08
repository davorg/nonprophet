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

Seed-list wording: Betrayed by a familiar friend
OT reference: Psalms 41:9
Ps.41.9: Even my close friend whom I trusted, the one who shared my bread, has lifted up his heel against me.
  Note: Cited in John 13:18
NT reference: John 13:18
John.13.18: I am not speaking about all of you; I know whom I have chosen. But this is to fulfill the Scripture: ‘The one who shares My bread has lifted up his heel against Me.’
  Note: Psalm 41:9

## Additional context selected by the drafting editor

Ps.41.3: The LORD will sustain him on his bed of illness and restore him from his bed of sickness.
Ps.41.4: I said, “O LORD, be gracious to me; heal me, for I have sinned against You.”
Ps.41.5: My enemies say with malice: “When will he die and be forgotten?”
Ps.41.8: “A vile disease has been poured into him; he will never get up from where he lies!”
Ps.41.10: But You, O LORD, be gracious to me and raise me up, that I may repay them.
John.13.19: I am telling you now before it happens, so that when it comes to pass, you will believe that I am He.
John.13.21: After Jesus had said this, He became troubled in spirit and testified, “Truly, truly, I tell you, one of you will betray Me.”
John.13.26: Jesus answered, “It is the one to whom I give this morsel after I have dipped it.” Then He dipped the morsel and gave it to Judas son of Simon Iscariot.
John.13.27: And when Judas had taken the morsel, Satan entered into him. Then Jesus said to Judas, “What you are about to do, do quickly.”
John.6.64: However, there are some of you who do not believe.” (For Jesus had known from the beginning which of them did not believe and who would betray Him.)
John.6.70: Jesus answered them, “ Have I not chosen you, the Twelve? Yet one of you is a devil!”

## Complete pre-review editorial record

```json
{
   "claim" : {
      "precise" : "John 13:18 explicitly applies Psalm 41:9’s bread-sharing betrayer to Judas as scriptural fulfilment.",
      "scope_notes" : "The scriptural application is explicit. Assess whether that establishes a specific advance forecast, while retaining the meal-sharing betrayal and noting that John omits the psalm’s trusted-friend clause.",
      "type" : "nt_rereading"
   },
   "claim_id" : "prophecy-110",
   "context" : {
      "shared_context_id" : "psalms-40-41",
      "summary" : "Psalm 41 describes an ill speaker, hostile visitors and betrayal by a trusted table companion; v. 4 confesses sin. John 13 places a partial quotation in Jesus’s words before he identifies Judas through the dipped morsel."
   },
   "critical_case" : {
      "reasoning" : [
         "Foreknowledge within John’s story is distinct from evidence that the psalm originally referred to Judas.",
         "John’s omission preserves a difference between the psalm’s betrayed trust and his portrayal of Jesus’s prior knowledge.",
         "The Gospel’s own use of the psalm is not an independent witness to the fulfilment relationship it asserts."
      ],
      "source_ids" : [
         "src-spurgeon",
         "src-ubs-41-9",
         "src-bsb-v59"
      ],
      "summary" : "Psalm 41 voices an ill person’s distress at an already described betrayal, not an explicit announcement naming Judas. John selects the bread-sharing and hostile-heel language but omits the trusted-friend clause; elsewhere his Jesus knows of the betrayal in advance. The psalm’s illness and confession need not transfer to Jesus for a selective Christian pattern to work. The quotation establishes John’s application, not independent confirmation that the psalm forecast this betrayal."
   },
   "human_review" : {
      "questions" : [],
      "required" : false
   },
   "publication_copy" : {
      "carousel" : [
         {
            "alt_text" : "Did Psalm 41 predict Judas’s betrayal? The psalmist laments a trusted companion who shared his bread and turned against him. John explicitly applies part of this verse to Judas.",
            "body" : "The psalmist laments a trusted companion who shared his bread and turned against him. John explicitly applies part of this verse to Judas.",
            "heading" : "Did Psalm 41 predict Judas’s betrayal?"
         },
         {
            "alt_text" : "John calls it fulfilment The shared meal makes the link concrete. John also presents Jesus announcing the betrayal before it happens.",
            "body" : "The shared meal makes the link concrete. John also presents Jesus announcing the betrayal before it happens.",
            "heading" : "John calls it fulfilment"
         },
         {
            "alt_text" : "John selects part of the verse He quotes the bread-sharing betrayal but omits the trusted-friend clause. The psalm voices its speaker’s distress; John gives that language a new application to Judas.",
            "body" : "He quotes the bread-sharing betrayal but omits the trusted-friend clause. The psalm voices its speaker’s distress; John gives that language a new application to Judas.",
            "heading" : "John selects part of the verse"
         }
      ],
      "scripture_excerpt" : "Even my close friend whom I trusted, the one who shared my bread, has lifted up his heel against me.",
      "title" : "Betrayed by a table companion",
      "website" : {
         "christian_case" : "John says Scripture is fulfilled in the betrayal by a bread-sharing companion, and Jesus announces it beforehand. Spurgeon reads Judas as the later counterpart to the psalmist’s betrayer.",
         "critical_case" : "The psalm concerns an ill speaker betrayed by someone he trusted. John quotes the shared-bread betrayal but omits the trusted-friend clause and portrays Jesus knowing beforehand. This deliberate application does not independently establish Judas as the psalm’s original subject.",
         "description" : "Did Psalm 41 predict Judas betraying Jesus?",
         "summary" : "John explicitly applies the shared-bread betrayal to Judas, while selecting only part of the psalm’s description.",
         "verdict" : "John deliberately applies the table-companion betrayal to Judas and presents it as fulfilment. This strong Christian reading is clear; the psalm does not independently identify Judas or establish the betrayal as a specific advance forecast.",
         "verdict_label" : "An explicit scriptural application"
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
         "locator" : "Introduction; exposition of vv. 9–10, particularly the partial quotation and trust distinction",
         "notes" : "Historical confessional interpretation; not evidence of an independently predicted event.",
         "publisher" : "Spurgeon Archive",
         "stance" : "christian_case",
         "tier" : 3,
         "title" : "The Treasury of David",
         "type" : "commentary",
         "url" : "https://archive.spurgeon.org/treasury/ps041.php"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "Robert G. Bratcher and William D. Reyburn",
         "checked" : true,
         "id" : "src-ubs-41-9",
         "locator" : "Commentary on Psalm 41:9",
         "notes" : "",
         "publisher" : "United Bible Societies; excerpt hosted by TIPs",
         "stance" : "critical_case",
         "tier" : 2,
         "title" : "A Handbook on the Book of Psalms (1991)",
         "type" : "commentary",
         "url" : "https://tips.translation.bible/story/translation-commentary-on-psalm-419/"
      },
      {
         "accessed" : "2026-12-08",
         "author" : "BSB Publishing",
         "checked" : true,
         "id" : "src-bsb-v59",
         "locator" : "Psalms 40–41; Psalm 30:3; 35:4; 70:2; John 4:34; 6:64,70; 13:18–30; 18:1–12; 20:19–20; Hebrews 10:1–10; Matthew 4:14–23; 5:6,20; 6:33",
         "notes" : "Checked against the pinned local BSB corpus. Displayed biblical quotations are BSB.",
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
         "John’s fulfilment formula and recognizable quotation establish deliberate scriptural use.",
         "Bread-sharing followed by betrayal gives the correspondence concrete relational force.",
         "John portrays Jesus foreknowing the betrayal; the narrative does not depict him discovering an unsuspected disloyalty."
      ],
      "source_ids" : [
         "src-spurgeon",
         "src-bsb-v59"
      ],
      "summary" : "John explicitly calls the betrayal scriptural fulfilment, and John 13:19 presents Jesus as announcing it beforehand. Spurgeon reads Judas as corresponding to David’s betrayer while recognizing that John quotes only part of the verse. The shared meal makes this narrower than a generic prediction that someone would have enemies."
   },
   "textual_issues" : [
      {
         "issue" : "Lifted his heel is an image of treachery or hostility in the UBS handbook, not a prediction that Judas would literally kick Jesus. John quotes only part of the verse, omitting the psalm’s description of trusted friendship.",
         "significance" : "material",
         "source_ids" : [
            "src-ubs-41-9",
            "src-spurgeon",
            "src-bsb-v59"
         ]
      }
   ],
   "verdict" : {
      "category" : "retrospective_rereading",
      "confidence" : "high",
      "summary" : "John deliberately applies the table-companion betrayal to Judas and presents it as fulfilment. This strong Christian reading is clear; the psalm does not independently identify Judas or establish the betrayal as a specific advance forecast."
   }
}

```

The drafting model verifies every objection against texts and sources, then records
it as `accepted`, `partly_accepted` or `rejected` with a reason. A model's assertion
never counts as a source.


## Verified source selections supplied by the drafting editor

Spurgeon, Psalm 41:9: “It is noteworthy that the Redeemer applied only the last words of this verse to Judas”. He suggests that Jesus’s prior knowledge explains the trust distinction; that explanation remains an inference. UBS on Psalm 41:9: “Part of this verse is used in John 13.18, as a reference to Judas Iscariot.” The record’s source metadata supplies the opened URLs and locators.
