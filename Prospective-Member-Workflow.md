A desire to improve the process for how prospective members join the club has been expressed a number of times over the past few years. This document describes the current process and problems identified with it, as well as a possible new process, and some questions for discussion.

## Current Prospective Member Process
This is my understanding of the current process, hopefully John or Dan will correct me where I'm wrong.

1. The prospective member makes contact with the club, by either:
    A.  Filling out the "Prospective Members" form on the club website: https://ctc.org.nz/prospective-member. This captures Name, Email, Phone, Cell Phone, Address, and asks how they heard about CTC and has a freeform box with a prompt "Ask a specific question about the club. / Ask a specific question about a particular tramp, e.g., can you put me in touch with the leader? / Tell us a bit about yourself : e.g. your previous tramping , your reasons for wanting to join the club, trips you aspire to when you are a member."
    The data captured by the form is emailed to the Membership Officer. It is not recorded in any database.
   
   B. Contacting the Membership Officer directly (probably via email, but maybe also Facebook, by phone or in person?).
2. The Membership Officer replies via email to the prospective member with more information about the club, including the latest club newsletter and a membership form. The Membership Officer keeps a list of prospective members (presumably in a spreadsheet?), and sends the newsletter  to prospective members every month.
4. The prospective member asks the Membership Officer for the contact details of the trip leaders for trips that they are interested in (or gets them from the newsletter they've been sent?) and contacts the trip leader asking to go on the trip.
6. The trip leader manually signs them up to the trip. If this is the first trip they've been on, the trip leader has to type in their name, email address, phone number, and emergency contact details. These are then stored in a list of "Non-Members" in trip signup database, so on subsequent trips the leader just selects them from a list
8. The prospective member goes on the tramp and asks the trip leader to sign their membership form.
9. After completing three trips, the prospective member sends the form to the Membership Officer (presumably either by taking a photo and emailing it, or giving them the paper form in person at a club meeting) and pays their subscription fee via bank transfer.
10. The list of membership applicants is submitted for approval to the committee via email. The committee votes to accept their membership (in my 6+ years on the committee I can't remember a time when a membership application wasn't accepted).
11. The Membership Officer checks that the prospective members have paid by looking at payments into the bank account.
12. Once the membership application has been approved by the committee, and the payment has been received, the Membership Officer creates a new account for the member by manually entering all of their details from the paper form into the club database.

14. The new member receives a welcome email, and can log in to the club website to sign up for trips etc.
15. The Membership Officer sends copies of every new newsletter to all prospective members who made contact within the last three months. The "Non Members" list on signup system is pruned periodically, but currently includes nearly 100 entries.

## Issues With the Existing Process
- There is a lot of duplicated manual data entering:
	- The prospective member enters their details on the "Prospective Member" form
	- The Membership Officer enters their details into their list of new members
	- The trip leader enters their details into the trip signup system
	- The prospective member writes their details on the paper form
	- The Membership Officer enters their details into the membership database
	This is adds a a lot of work to the Membership Officer role that could be streamlined
- Reconciling payments against applications can be tricky and time consuming
- We require people to print off the membership form, but not everyone has access to a printer
- Passing around paper forms is quite old fashioned
- Problems with updating the application form: Getting the updated form approved by the committee was a mission in itself, but then getting everybody to start using it was a real mission with trip leaders having a stash of old printed forms, and prospective members still using the form I'd emailed them initially months earlier. Having the entire application process online would be brilliant. The payment reconciliation isn't actually a problem for membership applications, but sorting out the renewal payments is another story.

## Proposed New Process
This is a proposal for a potential improved process - it is not intended as the final draft but as a starting point to spark discussion about what the process should look like.

1. The Prospective Member fills in a form on the website. This would capture their name, contact details and emergency contact details, as well as asking them to say a bit about themselves and ask any questions that they have.
2. Email verification occurs
3. The captured information is recorded in the club database in a separate "prospective members" table.
5. The Membership Officer receives an email telling them that a new prospective member has got in touch, and the Prospective Member receives an automated email confirming we got their application.
6. The Membership Officer sends a more personal email to the Prospective Member welcoming them to the club, gives them more information and a copy of the newsletter.
7. The Membership Officer can view the list of prospective members through the club database system, and access an easily copy-paste-able list of their email addresses. They can add any notes to a notes column,
9. Prospective Members sign up for trips in the same way as currently - asking the Membership Officer for the leaders contact details then making contact with the leader.
10. When signing a Prospective Member up for a trip, a list of prospective members is available in the trip signup system for the leader to select from.
11. Once the Prospective Member has completed their three days worth of trips, they will receive an automatic email inviting them to submit their membership application by clicking on a link that would take them to a page where they can pay by online card payment. Once the payment is received the Membership Officer would receive an email confirming their application.
12. The Membership Officer sends details of the membership applications to the committee for approval.
13. Once approved by the committee, the Membership Officer "approves" their application, carries out and required coupling, at which point they receive their welcome email and can access trip signup etc.
14. Prospective memberships expire after three months by default, but can be extended by the Membership Officer.

## Questions & Comments
- The above procedure removes the step where trip leaders sign the paper forms to say someone has been on a trip, and instead uses the fact that the trip leader signed them up to the trip. To work, this would require that the trip leader _removed_ someone from the trip list if they didn't show up for a trip, and also would put the onus on the trip leader to report any concerns they had regarding the prospective member to the committee (via the Club Captain). Is this ok?
Generally seemed to be happy with this.
- Should prospective members be able to log in to the website and gain access to some resources, e.g. the newsletter archive and some of the club documents?
-John - still send manually - puts personal touch, and get replies, keeps contact going
- Should prospective members be able to access the trip signup system and sign up for trips themselves? Or should they be able to log in and see the trip leaders contact details rather than having to contact the Membership Officer?
Preference to keep with current system
- Is there still value in having all membership applications "approved" by the committee, or could applications be approved by the membership Officer (and/or Club Captain)? Obviously changing this would require a change to the club rules and would need to be voted on at an AGM, but I think it is worth considering.
General feeling that expediting approvals would be good, but need to keep in place the filter to stop inappropriate people joining. Perhaps have approval by club captain and membership officer (both required) - with an ability to escalate to the committee meeting if there are concerns.
- In practice, we'd likely implement the new procedure in two phases, the first without online payments, with online payments added later.

# Discussion 16/3/2025

Alastair demoed a first cut implementation.

Still need to:
   - Add a "details" page to view prospective member contact details
   - Add ability for leader to "verify" that a prospective member came on a trip and wasn't a complete wally, as a toggle in the triphub UI
   - Once the member has sufficient days of verifcation (at least three days and at least two different trips) they get an email inviting them to submit their application, with a link to submit application.
   - Membership Officer gets an email to say they've submitted application.
   - Committee approves member once member has paid
   - Button for membership officer to make them a full member
   - Button for membership officer to "cancel" a prospective members membership

## States for prospective member:
  1. Unconfirmed (filled in form)
  2. Confirmed (email confirmed)
  3. Accepted (accepted by membership office as prospective, added to main table)
  4. Qualified (have done enough trips)
  4. Submitted (have submitted an application, pending committee approval)
  4. Rejected (rejected as spam)

Once they have been accepted, they are added to the main membership table as `prospective` members with status `Active`. Need to make sure this doesn't break anything else.
