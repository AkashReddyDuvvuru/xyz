This is first conversation "Here's the English translation of your Telugu audio recording (Standard recording 1.mp3):
00:00 – 00:13
 * Speaker 1: Well, I don't know whether you guys normally chill or not, but here... Ah, so basically I've shared two files with you. Alright?
 * Speaker 2: Yeah, okay.
00:14 – 00:54
 * Speaker 1: One is called UC P&L. What's in this is the rate cards given by the business team are added here. You must have already seen the dashboard, right? There's one for Transaction Profitability—you'll see it now. TLP means...
 * Speaker 2: Yeah, I saw these. Just like here, in the dashboard...
 * Speaker 1: You must have seen the details. Yeah, that's fine. So in that, TLP means Transactional Level Data. You'll also get dashboard access later—check it out in QuickSight. CLP means Customer Level Profitability. 1 P&L means both combined, more or less roughly, depending on the context. In what I gave you, what the distribution is, what the logics are...
 * Speaker 2: I saw it.
00:55 – 01:39
 * Speaker 1: So basically, an extension to this is UC P&L payment instrument. We try to make sure the data comes accurately at the transactional level itself. What happened in this is I gave them the existing rate cards we've been using. They said their rate cards aren't correct and need to be changed. Since they asked to change them, ingestion tables were used—you'll see ingestion tables in those queries. Using those ingestion tables, I checked what rate cards exist at the business level, updated those rate cards, and sent them over for validation. Once they approve that validation, there are currently some data metrics queries in here—V1, V2, here you go.
01:39 – 01:53
 * Speaker 2: Where should I open these?
 * Speaker 1: You can open them in Kiro or in VS Code. Open it and basically ask it to explain all the context—it'll explain it. There are different file details in here.
 * Speaker 2: Okay.
01:53 – 02:29
 * Speaker 1: That's one. I also put another one for you called 1 P&L CP. What I did in this is—there's already a UC P&L CLP, right? From that, we tried to prepare an APP CLP.
 * Speaker 2: Does APP mean Apps or...? 
 * Speaker 1: APP means Amazon Payment Products.
 * Speaker 2: Oh, Amazon Payment Products.
 * Speaker 1: So I wrote something related to that as well. It's also like a web page SQL, okay? I looked at it in SQL at the end of September.
02:30 – 03:03
 * Speaker 1: So basically what this is, I already closed out the distribution logics in APP for you, right? It's about how the SQL turns out if we use that.
 * Speaker 2: Okay, how they'd look...
 * Speaker 1: Yeah, how the distribution would be—I'd already shared some numbers by then. But again, we didn't put it formally in a dashboard or anything like that. So these two will come up. I've already given context for both of these in there, and I'll give you a bit more context. For today, go through all the details and queries in both of these. Go through them and ping me if you have any doubts.
03:03 – 03:35
 * Speaker 2: So in the end, what do they need?
 * Speaker 1: They need this exact thing—they'll change the distribution logics. When they change the distribution logics, you basically have to add those distribution logics into it, number one. It's the same in the other one too: if they say the rates are correct, you take it to production; if the rates aren't right, you pause it in production, analyze where the difference is, and replay it. Okay? In that UC P&L one, you have the data at each sub-category level.
 * Speaker 2: Okay.
03:35 – 04:08
 * Speaker 1: Start going through both of these. For now, you can head out—no problem at all. Just try to go through the queries, Excel files, and see what different data is in there. You already have the existing distribution logics, so take a look at how they extended that into this.
 * Speaker 2: According to that, we'll have to check the other one again.
 * Speaker 1: Yeah, if you have any doubts, just ping me and I'll explain it. From Monday, if you need a walkthrough, I'll set it up.
04:23 – 05:31
 * Speaker 2: When I'm asking you—if I have any questions about it...
 * Speaker 1: Just mention the name of one of the two—like say UC P&L or APP CLP. In this, the 1 P&L folder is for APP CLP, and UC P&L is for UC P&L. Alright? I'm a bit busy today, that's why. You must have gotten access too—oh, what you got isn't this, right? You must have gotten QuickSight access; check it once. It syncs once every two hours. Monitor it, and as soon as you're added in this... yeah, that's what I'm saying. I don't think anything else is needed, it's in audit right now. Once your name comes up from the audit sync, you'll get access. Okay?
If you meant Romanized Telugu (the original Telugu words written in English letters) rather than an English translation, or if you'd like this saved as a downloadable text or Markdown file, just let me know.
"

This is 2nd conversation
"Here's the English translation of the call:
Abhinay: Hello?
You: Hello? Hey.
Abhinay: Hey. Sorry, I was busy yesterday and didn't check my phone.
You: Hmm. That's why I messaged you in the morning, thinking you'd call when you're free.
Abhinay: Oh, in the morning I had a presentation. Hmm, okay. What did you send?
You: Uh... the file. I sent the file just so that if any changes are needed based on it, we can make them there.
Abhinay: Okay, one minute. So basically, "Customer..." (reading the file) "...GC bought, okay, September..." Ah, so basically in this, I know what problems will come up—since we're doing this at the month level...
You: Hmm... ignore it for the next month?
Abhinay: Ignore the next month. So whoever buys in that month and whoever spends in that month, take that same ratio. Number one.
You: Okay.
Abhinay: Okay? And number two—GC spent, customer total, unspent... ah, basically we need to make just one change in this.
You: Hmm.
Abhinay: The thing is, now you've got a ratio, right? For Customer 1, 2, 3, 4, 5—you got something like 33, 22, 44, 162... some ratio came out, right?
You: Hmm.
Abhinay: Take the inverse of these ratios. For example, in Issuance minus Redemption, suppose Customer A has 30%, Customer B has 40%, and Customer C has 30%.
You: Hmm.
Abhinay: You reverse that: Customer A gets 70, Customer B gets 60, Customer C gets 70. Normalize these three to make it 100%.
You: Okay... I mean, why are we doing that? I didn't quite get it clearly.
Abhinay: Haha, so basically... oh, you're asking why I'm saying that? You take the Issuance minus Redemption value, right?
You: Yes.
Abhinay: When you take the Issuance minus Redemption value, suppose there are three cohorts: Cohort A, Cohort B, and Cohort C.
You: Hmm.
Abhinay: For people in A, B, and C, suppose Issuance minus Redemption came to around 300, 300, and 400.
You: Uh-huh.
Abhinay: Okay? So according to what I told you yesterday, you'd distribute it in a 3:3:4 ratio as well.
You: Hmm, meaning it goes based on how much they spent?
Abhinay: I mean, whatever the overall revenue is, I told you to distribute it in that ratio. Now what you do is, instead of 3:3:4, make it 7:7:6. Okay? That adds up to 20 overall, so normalize it to 3.5 : 3.5 : 3.
You: Okay.
Abhinay: Did you understand?
You: Hmm, hmm.
Abhinay: And now, for all customers in that cohort, the same number gets distributed in that same ratio.
You: Uh-huh.
Abhinay: Okay?
You: Okay. Like, for those who spent zero, only in this way...
Abhinay: Oh, we're taking it at the cohort level, right?
You: Yes, okay.
Abhinay: So at the cohort level, the same revenue gets distributed to everyone.
You: Uh-huh.
Abhinay: Got it?
You: Okay, okay. Meaning for those with zero spend, we don't need to do anything special—just assign it according to this?
Abhinay: Yes.
You: Okay. And I've noted these down... Right now, are you free? I mean, there's one more thing, if you have a minute...
Abhinay: There's one more? What is it?
You: Uh, in one more... (muffled) ...no, that's all. If there's anything else, I'll let you know. Actually, even for this, what I did was: I converted everything to the customer level, and after that, I also calculated separately for each one how much it comes to—meaning for bill payments, instead of just customer level, how much was for bill payments, what percentage of that came from GC, and how much went out—I did both. I sent two [versions/tabs].
Abhinay: No, keep it only up to here.
You: Just the first one is enough?
Abhinay: APP customer level is enough.
You: Okay.
Abhinay: We'll look at bills and all later. For now, only in APP CLP—I gave you the normal flat [file], in that I just want how this GC revenue gets distributed to those customers, that's all.
You: Okay. Alright, this is enough for now. Are there any other changes needed?
Abhinay: No, this is the final logic for GC as well. Once you do this, I'll take a look at it.
You: Okay.
Abhinay: Hmm.
You: Alright then.
Abhinay: Okay.
You: Hmm, okay?
Abhinay: Hmm.
You: Okay, alright.
"
