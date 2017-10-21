# Problem

In light of the recent Equifax hack, we need to recognize that Social Security numbers were never meant to be a means of identification. If someone has your last 4 digits, they can figure out your first 3 by finding out when your were born, which leaves a comfortable 100 options to guess. easy.

Also, how annoying is it, when you move, to notify every place of your new address? Same goes for phone numbers, official name, etc. The answer is VERY ANNOYING.

# Solution

It's time to modernize the way we identify - it's called Moi (that's "me", in French). By scanning a legitimate form of id, running facial recognition through the phone's front camera will allow us to verify that the correct person is implementing the account. Then, by implementing a PIN/touch id, we can limit access to the account to only the legitimate user. By using blockchain technology, we can verify that all info is pristine, and not tampered.

Once the user is logged in, they can generate public keys to give to anyone needing to verify identify (i.e. background check, job application, etc.).  They will also have a token to give in place of their address (for anyone needing to contact them via mail, for example an account at a doctor's office). By setting up an API on our end, we can do things like verify the person's identity, return the person's mailing address, or other specified info. 

# Implementation

We are building mobile app (iOS) that verifies you the user is who they say they are, and then allows them to share important / public information with others. These types of information could include: 
* drivers license
* preferred email 
* phone number
* address
* social security number
* birthday
* whatever else you can help us think of.

Our backend will be implemented using Blockchain technology. We will be updating this section on the block chain more as weeks go by. The app will verify with tokens to the blockchain to securely retrieve the different forms of identification.  

# Table of Contents
* xxxxx

# Deliverables
* [Organization Chart](https://github.com/tylerku/moi/blob/master/wiki-images/ORG%20chart.pdf)
* [Roles and Responsibilities](https://github.com/tylerku/moi/wiki/Organization-Chart-and-Roles-&-Responsibilities)
* [Gantt Chart](https://github.com/tylerku/moi/blob/master/wiki-images/Moi.pdf)
* [Pert Chart](https://github.com/tylerku/moi/blob/master/wiki-images/Pert%20Chart%20-%20Moi.pdf)
* [Architectural Doc](https://github.com/tylerku/moi/wiki/Architectural-Doc)
* [Test Plan and Specification](https://github.com/tylerku/moi/blob/master/wiki-images/test_plan.pdf "Test Plan and Specification")