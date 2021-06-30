Every single type of user can:

* recover their own password
* delete their account


**Platform administrator**

* can create user groups (which correspond to NGOs, associations or groups of experts)
* can assign user group administrators per each user group
* can create pieces of legislation
* can edit / delete a piece of legislation (see the constraints for doing so)
* can set the consultation attributes for a piece of legislation (when the consultation starts, when it ends)
* can assign a piece of legislation to one or more user groups
* can start the consultation process for a piece of legislation
* can trigger a password reset for any user on the platform (the password reset e-mail is sent to the respective user's e-mail address)

---

**Expert** (regular user)

* can see all the pieces of legislation (with attached documents) that were sent for consultation to the user group that the user is part of, can see all the comments that were added to that piece of legislation, can see the consolidated form of that piece of legislation and the consolidated form created by the group administrator (if it exists)
* can add / edit / delete comments to ll the pieces of legislation that were sent for consultation to the user group that the user is part of

---

**User group administrator**

* is a type of Expert (regular user) and has all the Expert attributes
* can assign a consultation deadline to a piece of legislation that was sent for consultation to the user group that they administer
* can create a consultation committee for each new piece of legislation that is sent for consultation
* can assign Experts from within the user group to the committee
* can assign a person inside the committee to be the one who consolidates the final form of the legislation
* can read the consolidated form once it is finished and published by the Expert user who created it
* can create their own version of a consolidated law, using the law & comments as a starting point
* can send either their own consolidated form or the committee consolidated form to the platform administrator

---

**Consultation Committee member** (assigned role)

* is a type of Expert (regular user) and has all the Expert attributes
* this role is assigned by the **User group administrator** and it is tied to one particular consultation process
* this role can be unassigned by the **User group administrator** and it is tied to one particular consultation process

---

**Expert in charge of law consolidation** (assigned role)

* is a type of Expert (regular user) and has all the Expert attributes 
* this role is assigned by the **User group administrator** and it is tied to one particular consultation process
* this role can be unassigned by the **User group administrator** and it is tied to one particular consultation process
* can create a consolidated form of the piece of legislation after the consultation has ended (the deadline was reached)

---

The **Consultation Committee member** is assigned per consultation process, meaning that each piece of legislation that is sent to a user group for feedback has its own Committee. The Committee can only be formed from members of the same user group. The members of the Committee can se re-assigned. 

A Committee can have only one **Expert in charge of law consolidation** at a time. 

---

Questions that still need answers
* can a platform administrator cancel a consultation process? If so, what happens? Do the experts still see the piece of legislation? Do they still see the comments? If not, are the comments deleted from the DB?
* can a platform administrator revoke the possibility of a user group to consult on a piece of legislation? If so, what happens? (see above)
* what can a consultation committee member do that an Expert can't? 