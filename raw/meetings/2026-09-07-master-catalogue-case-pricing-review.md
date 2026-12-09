Title: USC X Tidal
Date: 2026-09-07 (source header: Mon, Sep 7, 2026)
Time: unknown
Duration: not stated (last timestamp 00:44:30)
Attendees (speaker labels as in source): Unidentified Speaker, Kaushal Bakrania, Preet Dave, Deborah and Jp, Matthew Abraham
Meeting type: test feedback and working session
Original file: USC X Tidal Transcript.txt
Transcription started by: not stated
---
[00:00:58] Unidentified Speaker: Senior developer.
[00:02:50] Kaushal Bakrania: Uh bail joil JP and then methyl bail method joy.
[00:03:18] Unidentified Speaker: Deborah and Jp are here. Hey guys.
[00:03:22] Preet Dave: Hi.
[00:03:23] Unidentified Speaker: Hi. Hi guys. Good morning.
[00:03:26] Kaushal Bakrania: Hi, good morning. Hi, good morning.
[00:03:31] Unidentified Speaker: Okay.
[00:03:44] Kaushal Bakrania: Matthew's there?
[00:03:48] Kaushal Bakrania: Not yet, I think he would be there.
[00:03:52] Unidentified Speaker: Yeah, he's here now. Okay.
[00:04:00] Kaushal Bakrania: Hi guys, good morning.
[00:04:02] Unidentified Speaker: Good morning.
[00:04:19] Kaushal Bakrania: Yeah, hey guys.
[00:04:22] Unidentified Speaker: Hi.
[00:04:23] Kaushal Bakrania: Vishal would be joining in a moment. I think it should start now, yeah.
[00:05:05] Kaushal Bakrania: So have you guys been using the system over the weekend?
[00:05:14] Unidentified Speaker: I didn't have time over it. I was kind of busy.
[00:05:19] Unidentified Speaker: So I didn't have any time. So I probably have nothing to speak about. I don't know if you what changes you made.
[00:05:30] Kaushal Bakrania: so over the weekend and today, we made many changes. So first that was the about the bug, that reporter bug feature, you weren't able to access that. We've added that.
[00:05:45] Unidentified Speaker: Yeah.
[00:05:46] Kaushal Bakrania: And that another thing that we discussed have also been implemented, which was the screen was getting blurred whenever you're trying to confirm and sync. All right. Okay.
[00:05:59] Unidentified Speaker: Yeah. Yeah.
[00:06:00] Kaushal Bakrania: So now it allows you to check what's written and it doesn't get blurred. Yeah. Okay. Good.
[00:06:11] Kaushal Bakrania: What about the master file? Remember, we were looking at something in the master file.
[00:06:14] Unidentified Speaker: Yeah, yeah. I'll share my screen for that. Yeah. So what I found was.
[00:06:22] Kaushal Bakrania: Are you guys able to see my screen?
[00:06:42] Kaushal Bakrania: Remember I I'd ask for when I enter something, I can see the whole list of items I entered for that invoice.
[00:06:50] Unidentified Speaker: Yeah, yeah. I think Preet have added that.
[00:06:55] Kaushal Bakrania: Yes, Preet? Yes, yes, yes.
[00:06:58] Unidentified Speaker: Yeah, so that's been added.
[00:06:59] Kaushal Bakrania: So I think we should be able to use the invoice number and so for example this has two items Yeah, so now you can search by vendor invoice number Because we haven't pushed this, this is the production link and this one is QA. So in production, we had added this fix. These fixes are just in QA right now. So what's the process is that once we these features once we fix these bugs um ius she says qa so she'll you know once again check all of the things that we've done she'll give us feedback and then on friday we'll push everything into the production so that's why currently we're not able to see it here right now if you try to you know use invoice number to search on master catalog currently you won't be able to but today I think I'll be IOSU will be done everything and by the morning tomorrow when you guys wake up I think we should uh we should have already pushed everything into the master so you'll be able to see all the changes tomorrow morning yeah and in French fries you see I think uh it was this one second of July invoice that yeah and the price is here was supposed to be from uh one f one case equals to four pieces and one piece equals to two kg. So it it was supposed to be two point five kg for our use case because uh if you see it here it was two point five. So that's why it is counting one case equals to eight kg, not ten kg. Oh, okay. That's why it is the front the price, okay.
[00:09:25] Unidentified Speaker: Yeah, so that's why the case weight for 10 kg was different. Okay, so all I have to do is go in the master file and change two to two point five for that. That's how we correct it. Yeah, so that's how we correct it.
[00:09:37] Kaushal Bakrania: For 2.5, if you do it, and once you save it, yeah this will be corrected and it will change information yeah yeah okay yeah all right okay yeah and another thing that we found was uh if you see currently for french fries we have so many things here yeah and this french fries these both came from same Lawrence inv Lawrence marketer.
[00:10:11] Unidentified Speaker: But they are both from different invoice. So this French this French fries came from this invoice and the another one was from this invoice.
[00:10:19] Kaushal Bakrania: But they both have the same green.
[00:10:24] Unidentified Speaker: So when I when I'm actually entering, I shouldn't put the boxes, I should delete boxes from the description there.
[00:10:29] Deborah and Jp: I like one of ten French fries. Two boxes, franchise, ten boxes.
[00:10:33] Unidentified Speaker: delete that in fifty of those separate. Sorry to interrupt. Uh we are removing the whole boxes uh logic that we had, you know.
[00:10:46] Preet Dave: I saw that is very annoying to get uh ten boxes, five boxes in the description name uh with the item. We are working on a feature that would completely remove that boxes, brackets from the master catalogs, the exact how we want it.
[00:11:02] Unidentified Speaker: Yeah, and put it in a separate column or something. Yeah, yes.
[00:11:07] Kaushal Bakrania: In this, yeah, in this change, we just finished developing these features that we discussed Friday because Saturday Sunday we were on leave, and Monday today morning, we started. Building this fixes it was just done before the you know our call so we haven't checked it yet but I I usually will check everything all the fixes that we made and it will be able you will be able to see tomorrow but what we're you know trying to do is that all these things that is saying you know 10 boxes I think in here it won't be there but in here you'll find it It's 360 CT, two boxes, 4 into 2 kg, 1 box, 1 box.
[00:11:55] Unidentified Speaker: Yeah, we don't want this in master catalog.
[00:11:58] Kaushal Bakrania: So all these things, all these things that would be, you uh limited into packing list, plant invoice and potential generator. So that yeah.
[00:12:12] Deborah and Jp: But by the way, remember when I was going to the master catalog, I saw the case price when I when I pressed case it had the same price as a pong price I yes notice that anyway at all um like um if you put pong if it really drop down you see the pong price if you really drop down you see key the price and if you case you see the pong price the case it was in reflecting case price I remember seeing that but I can't remember which item it might have been french fries in the master catalog yeah like say price per case right okay price per case okay.
[00:12:45] Unidentified Speaker: That's 46, which is not, you know, that's per case.
[00:12:48] Deborah and Jp: It can be per case.
[00:12:49] Unidentified Speaker: That should be 100 and 33.
[00:12:52] Deborah and Jp: Something like that. You know?
[00:12:53] Kaushal Bakrania: So, so, so, what it's it's not per case, it's per kg. So, if you go into here and uh, let's say this button, if you push the edit button, it will say how it is converting pieces to LBS. So, one piece is equal to one LBS, it's same. Yeah, and we are use for that we are using unit as case. So that's why it's showing you one case per one LBS. So this price $46 is per kg only. This is per kg price, but we are showing yeah that's per kg price.
[00:13:32] Unidentified Speaker: But we have used unit case here. So that's why it is it is coming up as one case equals to one LBS.
[00:13:40] Deborah and Jp: so that that is just where you got the data from the case, kind of thing.
[00:13:44] Unidentified Speaker: Yeah, see, I'll so I, in other words, um, I was I was thinking the case was 46 dollars and a pump was 46. I know that can't be the same figure, but I thought something was wrong.
[00:13:55] Deborah and Jp: is just um so that price that you did was from see uh 4th of September.
[00:14:02] Kaushal Bakrania: So, if you go into here in this invoice, that price came from B from now. You've used pack unit case and for one case we have we have one unit and that unit is one pound so so that's why we are currently using one case equals to one pound so then I should actually pass you this I should put one pound then yeah yeah so pay back pack unit should be pound pound so it will come correctly yeah yeah then it'd be like uh then it will be you know showing this is even correct as well. We are using one case equals to one pound so that's fine as well but when it go when it goes in the master file it's it is showing that it came from a case because it is uh showing you per case but per kg price is the same as well. Yeah, but but when you're when when they when you when you when you go by the kissing and put the um KT price, when they get it not changing, it's not changing.
[00:15:11] Deborah and Jp: Let's go by the drop down there by the case. Yeah. Um and put per kg yeah or it still stays for effects or it doesn't show okay and and pong it it does okay so yeah it it stays forty two.
[00:15:25] Unidentified Speaker: It stays forty two per per pound.
[00:15:27] Deborah and Jp: So right then truly, when I'm looking at prices, have to look for a case price for um for a case price for French rice, I should not it it would not take up that that forty six dollars a case it would it would just show forty six dollars a pound. Yeah, so sometimes you might ask for sometimes they might ask for a case, one case, they want two cases, you know.
[00:15:51] Unidentified Speaker: So I have to use identity pong or the kg.
[00:15:59] Kaushal Bakrania: Because if you see here, we've used a pack unit case. So that's why this line is using case.
[00:16:07] Unidentified Speaker: We have to change it and use LVS here.
[00:16:20] Deborah and Jp: So I should really the the but the better thing is to put at the pong. When I'm dealing with um is that the better thing?
[00:16:33] Unidentified Speaker: I don't think I think it's fine. Okay, all right, yeah. So now, if you see here, it's coming 4602. All right, yeah. Okay, but I'm but when I had case there doesn't upset the prices per pong and per kg it remains it's correct. The pong and kg price is correct. That's what you're telling me, right? Even if I put that case, right? It shows six dollars a case, but it's not upset it's not upsetting, it's not making my pong price and kg price incorrect. It's just that is where you're getting it from, the case. Yeah.
[00:17:09] Kaushal Bakrania: it might be showing you per case price but that per case means per pound because we are using conversion one case equals to one pound oh that's one case yeah and it won't be the same every time so if sometimes you feel that the price is not correct you just go into the edit button and you will see that how we are converting the price so one piece every one piece which will be filter when I have to when I have four okay 46 yeah so whatever that conversions and whatever the unit you see here will be used every time. So see this is the prices it can it will show you here.
[00:17:52] Deborah and Jp: 46 a pound and 46 dollars yeah yeah and then for kg we have 101 yeah and this piece is 46 a pound one pound and the other one is what grams.
[00:18:05] Kaushal Bakrania: This is grams, yeah, and then this is uh ounce.
[00:18:13] Kaushal Bakrania: So, for this, yeah, so for this item, we can price in this many this many units.
[00:18:20] Deborah and Jp: Okay, right, so pieces is like packs and bottles, etc.
[00:18:26] Kaushal Bakrania: Yeah, okay.
[00:18:30] Kaushal Bakrania: And this rounding error is coming because we are converting 0.02.
[00:18:39] Unidentified Speaker: Yeah. That is because we are using USD and TTD and we are converting all the time.
[00:18:51] Unidentified Speaker: Um um could you show me an example of uh like uh a a dry store is good? Like soy sauce or something like that, you know, ketchup like that.
[00:19:16] Kaushal Bakrania: So, here, right, okay.
[00:19:25] Kaushal Bakrania: conversion and this is the price. So for our use case, we'll use yeah, we'll use just 10 for now.
[00:19:35] Unidentified Speaker: Let's check this in the master five. How about how treated this cases? And that's it.
[00:19:45] Kaushal Bakrania: See how it looks.
[00:19:58] Kaushal Bakrania: So this is per case ten dollars, per piece that is uh zero point eighty three because one piece equals ten.
[00:20:08] Deborah and Jp: divided by 12 and delete those so the case price is really a capital something. No, but it's just he just gave us an example.
[00:20:19] Unidentified Speaker: Oh, that's that. Yeah, for it for it. I will show I'll show something dividable by 12. Well, at the price, I thought it was okay. Item price, okay. Oh, I saw it. Item price, okay. So if we use 120. It's ten dollars. All right. Yeah. See how it shows.
[00:20:38] Deborah and Jp: Does it show a case price here in the um in the master file?
[00:20:42] Unidentified Speaker: When you go there, I want to see. Does it show a case price in the actual um let me see? This is um what do you have for case here price for case that's a bit yeah.
[00:20:56] Deborah and Jp: that so if I if I want the if I want to quote a case of that particular item I can use we could use this 200 and something dollars yeah yeah but but um all right that's okay if they ask for one case I could quote that if they ask for one button like a quarter button so counselor it looks like we figured out the um conversion logic yeah can't do one piece Why for French fries?
[00:21:23] Unidentified Speaker: I can't do it like this one, please.
[00:21:25] Deborah and Jp: The French fries, you could, you just need to have the packaging four by 2.5 kg. I need to put it like that.
[00:21:34] Deborah and Jp: What do you mean? Kaushal, just like how we had the Sarachi, right? You can see a case price was 100 and something. So if the person asks us what they want two cases of Sarachi sauce. I will just use a case price.
[00:21:53] Kaushal Bakrania: So the code generator will use 120 for one case, so 240 altogether for two cases, and then it will connote USD for today's exchange rate and code that rise.
[00:22:06] Unidentified Speaker: Tell me something.
[00:22:07] Deborah and Jp: For French rice, if they ask also French rice, they want two cases of French rice.
[00:22:15] Unidentified Speaker: You notice how this has a case price of 120.
[00:22:17] Kaushal Bakrania: with French price um what I'll have to do to do the case to put the case price I would have to get the yeah so to get the case price this is the correct yeah so in one case we have four piece not four piece but I think yes that yes that that is I the correct should be four pack four pack yeah pack so one case it has four pack and one pack is equals to 2.5.
[00:22:46] Unidentified Speaker: Right. Is this correct? Yeah. Yeah. That's correct. So therefore, for the easy thing, what we'll do is we'll use something that is easily measurable.
[00:22:58] Kaushal Bakrania: So for example, 100 or maybe 2500 dollars for this case.
[00:23:10] Kaushal Bakrania: And it's already saved.
[00:23:12] Unidentified Speaker: Now we're Where did we save it?
[00:23:19] Kaushal Bakrania: Yeah, this one. So offense price to the to this 2500, and as we discussed, this will be removed from now on.
[00:23:29] Unidentified Speaker: It won't be there. Yeah, and item price would be 2500 per case. So here per case.
[00:23:36] Kaushal Bakrania: Okay, So then it will appear in the master file so I can so I'll create price.
[00:23:41] Unidentified Speaker: It is currently showing the old prices. I'll I'll have to refresh. Okay. So so uh end the end the vendor file update. How how is it how how out of data vendor file? I'll just put like um put four by two point five feet here as the pack in any vendor and the vendor file updates.
[00:24:01] Deborah and Jp: Configure like that.
[00:24:05] Unidentified Speaker: Sorry?
[00:24:08] Deborah and Jp: So I have to make the changes here, right? But if I have to upload the, if I if I'm uploading the initial invoice from the vendor file, how's the best way to place it up in the vendor file to get this format? A case price?
[00:24:23] Unidentified Speaker: Yeah.
[00:24:24] Kaushal Bakrania: You know, like how's the best way to actually structure it? So the best price is this. If you use case, then master catalog would be priced per case. If you use pound here, impact unit, master catalog, it will be saved as month as saved per kg.
[00:24:44] Unidentified Speaker: Okay, so yeah, so but but if I use case and I put the pattern as 4 by 2.5, it could calculate everything automatically for me.
[00:24:53] Kaushal Bakrania: It's best to use the case price when uploading then, yeah, yeah, it automatically calculates the per pack price and then then eventually you could calculate the pump price and the kg price exactly because sometimes the in the RFQs they ask for cases and sometimes they ask for pumps yeah so yeah so so for example for this one we have you have given the case price yes yes that is one hundred and fifty dollars per case right yes and in master catalog the price will be per case but if you don't do that and if you want to use per kg price that then you have to use pack unit kg in here and uh let me see how this went let me see how this went in any master cartoon this particular entry let me see how it went in any master cartoon I'll show in master catalog for this one I'll show you how it's saved let us see it this is the I think yeah this is the one two seven zero seven four so this is the one two seven zero seven four yeah so it has um one case has four PCs and one piece equals two point five kg.
[00:26:22] Deborah and Jp: Okay, I don't know okay, let me go to the columns behind. Let me see the columns at the back of the um you know um the actual what are the columns to the right behind behind the C.
[00:26:34] Unidentified Speaker: Yeah, yeah, let's go here.
[00:26:36] Deborah and Jp: So let's see a case price, okay. One case price, yeah, with VAT.
[00:26:41] Unidentified Speaker: So this is without VAT and this is with VAT.
[00:26:47] Kaushal Bakrania: okay well this is mastercat log and if we click draw on the um drop down by um by the extrong okay does it change automatically does it change yeah okay but but I'm not seeing anything no yeah so so I think there there's some issue with not showing that that that's why it's not showing up here but in in the quotation generator we have already checked and it is showing correctly because if you can see here to refresh it, yeah, yeah.
[00:27:21] Unidentified Speaker: I thought when you drop down, it will calculate it back. No, it does, it does drop in it.
[00:27:30] Unidentified Speaker: It does. That is the glitch, yeah.
[00:27:33] Kaushal Bakrania: Because it should, yeah. If you see here when I didn't see it, I thought it calculated it. I thought look when I go when I don't when I go in drop down I see a case one 150 then I put on a song I put on C equivalent of a Pong price and then a KG price yeah that's how it will be that's how that's how it's gonna be that's how it's gonna be yeah I think uh for that there's some glitch or maybe we we have to fix that because you see this is the current one this was last updated on third and this was on seventh so I think in between we have fixed uh this bug but this is that's why it's still data so if we update it back we
[00:28:17] Deborah and Jp: yeah make sure the sentence yeah I I am I'm assuming uh krishal is like like if if the particular rfq asks for kg I would just click click the kg you know yeah if it asks for pong I will click the pong of French right. If they ask for a case, I will click the case and the correct price would appear for a case, pong, or kg, depending on what they're asking for.
[00:28:43] Unidentified Speaker: I'm just assuming that's how it's going to be. I thought I would see it in the master file.
[00:28:47] Deborah and Jp: I thought when I click on it, I would see the information there as well.
[00:28:51] Unidentified Speaker: Yeah. So the only problem, yeah, I understand.
[00:28:55] Kaushal Bakrania: The only problem is this is this old data, and after this, and in between seventh and bit this is third of September and seventh of September. So between these four days we fixed one bug that was because of this the conversion was not happening. So this is new data for so all the new data has the current prices which is correct per peck per kg per L B I it is even showing you that per peck we have two kg okay I understand.
[00:29:24] Unidentified Speaker: So but but when uh when I got when I got newer um banded voices, it come out properly. It will come up, yeah, it will come up. Okay, I'll see yeah. All right, okay.
[00:29:37] Kaushal Bakrania: Um yeah And uh g anything uh the the other problem that not problem but I'll say the other thing that we were wanted to ask you is that guys in master catalogue let's say for this these three egg three French fries, they're all same. They all came from Lawrence, but from different invoices. Would you prefer three entries over here or would you prefer just one in entry in here so that you don't see it messing? Because if you allow more than one entry for one item, your master catalog would be full. Yeah, it would be more than currently it has I think 500 something items.
[00:30:24] Unidentified Speaker: Is that right? All of them.
[00:30:26] Kaushal Bakrania: Currently it has 463, but if we if you go operational fully, I think it would contain more than 10,000 lines if you allow more than one entry per second.
[00:30:46] Unidentified Speaker: That's the front thing. Is expected not possibly high? If we see three, what Oh, for Lawrence.
[00:30:53] Deborah and Jp: yeah. But should we, um, you see how it's a different lights up? It is only one item, skin, but only items. How much items you think you want to see, give me an example. So, like the French fries you see, and five rows of French fries, yeah, for Lawrence.
[00:31:13] Kaushal Bakrania: Yeah, they all came, they all came with the same price, but came in a different invoice.
[00:31:18] Unidentified Speaker: You see, this is 271, 713. Right, so what I'm asking you guys is that.
[00:31:26] Kaushal Bakrania: they are all the same thing. If we contain more than one row for the same item, then your master catalog would be full of items.
[00:31:39] Unidentified Speaker: Currently it has 500 lines, yeah, but once we open this, you will have more than 10,000 lines because your product category, you have vast number of items that you guys offer.
[00:31:49] Kaushal Bakrania: if it's the same price it should have show us one yeah definitely same supplier same item same price you should just show us one same yeah so show us one so all this it is just the same it it all came from lawrence so we what we'll do is we will use separate lines for separate supplier but if there's only one supplier only one line yeah And yeah, and I guess there will be the latest dates that we have, the most current dates.
[00:32:26] Unidentified Speaker: Okay.
[00:32:27] Kaushal Bakrania: And for but but if we do that, Deborah, then you wouldn't be able to, you know, check the invoice number and check that.
[00:32:37] Unidentified Speaker: Yeah. What I just sent up. Oh, I see.
[00:32:42] Deborah and Jp: I see. Yeah. When I update the dependent voices, it goes like go into the masterfield and see what I entered and how it treated. If you do this, I cannot see like all like if I have the if I have the dependent voice now, right? And then I go in the master file and I can see everything that went in. But if I do the last one, I would see that later. It will be all over if. Yeah, no?
[00:33:14] Kaushal Bakrania: Sorry to interrupt guys, but even if we do this uh in a way that uh all the vendors get updated prices instead of having multiple rows for the same vendor, uh Deborah you would be still be able to search the vendor invoice number and see what the items were updated in the master catalog. As what we are gonna say as is that this item has been updated in master catalog so even after we make this change that same vendor items with same suppliers they are just updated instead of having multiple rows you would still be able to have that feature that you like that you can just search up the invoice number and you would be able to see what items were updated recently so that's gonna be joking Okay, I'll still be able to see that.
[00:34:01] Unidentified Speaker: Yes, ma'am. Okay, all right.
[00:34:06] Kaushal Bakrania: Yeah, you see, I'll probably use that feature at the beginning just to make sure we enter it properly into the um master file, you know.
[00:34:14] Unidentified Speaker: Yeah, I just want to, I just want when we start entering, when we come live, I just want to go through and make sure they are entering it properly, you know? Yeah.
[00:34:27] Unidentified Speaker: And for this, yeah. But after after I get the confidence, I will, you know. All right. Okay. Anything else again, JP?
[00:34:37] Deborah and Jp: You had, um anything else we have to s we we discuss again that we covered everything?
[00:34:44] Unidentified Speaker: Yeah, I think we called everything. Right. So I can be able to use the bugs now. Yeah, so how I just just give me an example if I go into if I'm yeah.
[00:34:55] Unidentified Speaker: feature where you can report a problem after it can alter it. Yeah, he said so. So, I just want to see how to do it. Let me just show us a sub please. Which feature? The bug feature.
[00:35:08] Matthew Abraham: Let's say we uploaded voice and it's not has the error. How do you report it?
[00:35:16] Unidentified Speaker: This is the one. So, this is the old one.
[00:35:20] Matthew Abraham: In this one, once we go into vendor invoice, when you go inside a vendor invoice, then the button disappears.
[00:35:29] Unidentified Speaker: Yes, but fixed one, fixed.
[00:35:32] Kaushal Bakrania: So, this is the one the button is coming up.
[00:35:39] Unidentified Speaker: Yeah, so this was like this in a sidebar.
[00:35:43] Kaushal Bakrania: but that we have changed and it came up as a dark highlighted one that will always be there no matter which screen you are on.
[00:35:52] Unidentified Speaker: Oh, I'm going to turn event and voice. Let me see. Let me go into an event and voice. Oh, it's there. Okay, click it. Let me see. Click it. Okay, yeah, we can report now. Okay, cool. And you will see, you will see this on your end. Whatever we report, you will see it on your end. That's that's a related part, the actual invoice I'm talking about. Okay, all right, all right, yeah, okay. I'll do it in here now.
[00:36:21] Kaushal Bakrania: I think that would be it, guys.
[00:36:24] Unidentified Speaker: Okay, all right, guys. So, what I'm gonna do, I'll just try to upload more invoices and we'll see what happens. All the changes being already so, um.
[00:36:35] Deborah and Jp: it'll be a a good test, you know? Yeah, yeah, sure. But we spoke about we spoke about when we upload in the invoices and I see boxes, they'll put in a separate column for me for my client advice and the packing list, you know?
[00:36:52] Unidentified Speaker: Yeah. Yeah.
[00:36:55] Unidentified Speaker: You'd be all these features, this bug feature and the separate vendor invoice boxes feature, you'd be able to see it tomorrow. By the yeah, by the morning tomorrow. Yeah, that would be okay.
[00:37:09] Deborah and Jp: All right, I asked Lawrence if he could instead of writing if you give me some um blocks, um, letters, block the letters instead, you know, to make it easier.
[00:37:19] Unidentified Speaker: Yeah, that's great, actually.
[00:37:21] Deborah and Jp: That's great, He said, He said, No problem, um, and um. Basically he put pongs in left hand side and cases in the center based invoice.
[00:37:32] Unidentified Speaker: So I took the s state of that format as well.
[00:37:35] Deborah and Jp: So you know it'll be easy, you know.
[00:37:38] Unidentified Speaker: But um I know when when we upload Lawrence Pongs, all the pongs used to come up just before the woods. I don't know if you did those punks before the woods, you know. When um every time I upload Lawrence invoice, yeah he have a number and he pongs next to it.
[00:37:53] Kaushal Bakrania: and the pongs used to come into the words the description okay you know yeah I have the book and it it's all all the pongs and you know yeah what you told me to copy was control copy and control V control C and control V oh control C and control V so I can just have to I just have to touch that's for control V and all those things Okay, I'll try that.
[00:38:26] Unidentified Speaker: Okay, anything else?
[00:38:30] Deborah and Jp: All right, so I think it has uploaded some more stuff and more rich I can see. Sure.
[00:38:37] Unidentified Speaker: All right. Yeah. Okay.
[00:38:43] Unidentified Speaker: Deborah, I had a question that can you ask?
[00:38:46] Preet Dave: like uh when you mentioned that you were talking with uh you know lawrence marketing can you just ask them and have a format that you want invoice in this format and they actually follow it or is like they would not really follow it they would follow it so if I ask them to um um I I told him I um I think he he will follow it it.
[00:39:11] Unidentified Speaker: Oh, that you know, that's really nice. Uh, because if we were to have that liberty, we can give you a format and you know that would get us accuracy to 100% every single time. Okay, we can do that then for Lawrence. Only be for Lawrence, though. Yeah, only for Lawrence.
[00:39:27] Deborah and Jp: Lawrence will do that for us, you know? Yeah, only for all the suppliers. But Laurence, you see, is he in Lawrence Bill? He had the he have one in the quantity and have case any description. So they're picking up case as the description.
[00:39:43] Unidentified Speaker: That is why he's picking it up and he has boxes in the center. You know? Yeah.
[00:39:49] Deborah and Jp: Unless I tell them put one case in the quantity column. You understand? Yes, yes, yes. Yeah, but what were you suggesting for Lawrence? Not alone, yeah. Paita Lawrence alone, because we have a good relationship with him, you know?
[00:40:06] Unidentified Speaker: Very good.
[00:40:07] Deborah and Jp: But the other suppliers who fix India formats, you know? Yeah, correct, correct.
[00:40:12] Preet Dave: But you know, what I would do is that I would run some test and find the best format for Lawrence that would get us that accuracy. Also, if you know we wouldn't we are what we are currently doing is that we s uh see a bunch of invoices for a particular vendor and try to find the format. So it's not a problem, anyways. But yeah, I'll definitely have something and discuss it with caution.
[00:40:38] Unidentified Speaker: Okay. All right.
[00:40:39] Deborah and Jp: All right.
[00:40:41] Unidentified Speaker: But he yeah, but he was here.
[00:40:43] Deborah and Jp: I think one of the things just looking at his bill right now, if you can move that case from my description, but you know, put a case in the other side.
[00:40:51] Unidentified Speaker: You know? Yeah, yeah, I get it. Yeah.
[00:40:53] Deborah and Jp: I, but he but then I don't know if you have enough space. I you say we have one case, one case, one case. I told him don't put case there again, put the weight there and k and put the put the case in the center the file, you know?
[00:41:07] Deborah and Jp: Ninety five ninety nine percent of the time he will put the weight on the left hand side, like a hundred pounds of chicken and then he'll put us five boxes, then you'll have twenty pounds of this, you know.
[00:41:16] Unidentified Speaker: But this time he put one case and then he put his weight.
[00:41:19] Deborah and Jp: So I told him to be consistent and I think the easier way might be to put the weight on the arm.
[00:41:24] Unidentified Speaker: the left hand side and the boxes inside for us. You know. But but the case but but the weight ov the description of the thing always have pongs and breast chicken breasts. Pongs and it always has that pongs thing coming and they all can eliminate the pongs thing? Oh, I don't know.
[00:41:43] Deborah and Jp: Or should them put it in the left hand side, the other column?
[00:41:46] Preet Dave: uh, I would not have a definite answer right now, but let me talk with caution once and let me get you something really solid so you don't have to go back and forth with them.
[00:41:57] Unidentified Speaker: Yeah, okay, yes.
[00:41:58] Deborah and Jp: So, if you then I will talk to him, but he didn't have a problem using to stop using cursive and use block.
[00:42:04] Unidentified Speaker: He said, Okay, yeah, and um, really nice thing, yeah. Yeah, sure, sure.
[00:42:12] Deborah and Jp: I think because his system is manual, that's why he, you know, the other, the other suppliers, they are computerized, wouldn't be able to make kind of changes, you know? Yeah, yeah, correct.
[00:42:24] Unidentified Speaker: Yeah.
[00:42:25] Kaushal Bakrania: And you do give this Lawrence guy the PO, right? For every order? Yes, yes, yes. He gets a purchase order.
[00:42:33] Unidentified Speaker: Yeah. Okay. Okay. All right. All right. So after so after I'll enter some more pendant voices.
[00:42:44] Deborah and Jp: So after what direction we going now?
[00:42:48] Kaushal Bakrania: We're going the master between the master file and your inbox and check if the inbox is correct working correctly or not. We are already speaking with SIP. Ship show team and they have said that they will implement this feature for us and we can implement for ourselves as well. Once we get the TED business account, we'll use that so that all the inbox in the inboxes that you're seeing ship show notifications, you don't have to go into the ship show now once we implement it.
[00:43:30] Unidentified Speaker: It'll always show up in here and you'll be able to access that in here. Yeah, okay. Yeah, um, so what we can do is invoices now, so I can pay them off, okay? Ship serve, yeah. Um, should we so enter more vendor invoices?
[00:43:45] Deborah and Jp: Should we do a look at an RFQ, makeable RFQ and test that?
[00:43:48] Unidentified Speaker: Yeah, definitely.
[00:43:53] Deborah and Jp: Once that converts in, logic is there, it will work now. Okay, and they will do a test on a small RFQ and stuff, you know. You're making RFQ. And content it is.
[00:44:04] Unidentified Speaker: Yeah. All right. So I think this is that that was a big step. I think a big step that we did. Okay. All right. So all right. So we're do the RFQ and the vendors today, between today and tomorrow, right? That's what you could you have time for that? Yeah. All right. Okay. All right. So we'll we'll do more stuff. All right.
[00:44:30] Unidentified Speaker: Take care everybody. Have a good day for tomorrow. Bye-bye. Have a good day. Bye.
