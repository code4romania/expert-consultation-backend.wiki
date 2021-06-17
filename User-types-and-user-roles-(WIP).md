**Platform administrator**

* can create user groups (which correspond to NGOs, associations or groups of experts)
* can assign user group administrators per each user group
* can create pieces of legislation
* can edit / delete a piece of legislation (see the constraints for doing so)
* can set the consultation attributes for a piece of legislation (when the consultation starts, when it ends)
* can assign a piece of legislation to one or more user groups
* can start the consultation process for a piece of legislation

---

**Expert** (regular user)

---

**User group administrator**

* is a type of Expert (regular user) and has all the Expert attributes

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

---

The **Consultation Committee member** is assigned per consultation process, meaning that each piece of legislation that is sent to a user group for feedback has its own Committee. The Committee can only be formed from members of the same user group. The members of the Committee can se re-assigned. 

A Committee can have only one **Expert in charge of law consolidation** at a time. 

---

Questions that still need answers
* can a platform administrator cancel a consultation process? If so, what happens? Do the experts still see the piece of legislation? Do they still see the comments? If not, are the comments deleted from the DB?
* can a platform administrator revoke the possibility of a user group to consult on a piece of legislation? If so, what happens? (see above)