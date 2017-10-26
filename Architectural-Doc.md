![](https://github.com/tylerku/moi/blob/master/wiki-images/Architecture%20Moi%20-%20Page%201.png?raw=true)

# UI
The mobile app will be an interface written for the underlying technology, and will be an iOS app written in Swift.
##	Views:
###		ID scanner:
The purpose of the ID scanner is, simply put, to scan an appropriate ID and store the data. It should work with Driver's license, passport, and any other government-recognized form of photo ID. This is probably best implemented as a 3rd party library that uses the phone's built in camera.
###		Face Scanner:
Similar to the ID Scanner, the Face Scanner needs to scan faces to compare against the photo ID. It should use the phone's front camera, and not allow users to import a photo/scan a picture.
###		Confirmation:
If the facial recognition succeeds, this view will confirm that the info collected from the ID is correct. It should not allow the user to modify the info. If the info is incorrect, the user should simply re-scan the ID for clarity.
###		Home Page:
The Home page is the bread and butter of the application. It should allow the user to scan new identification documents, update their info, and generate secure keys. There will be three levels of keys- basic, which just confirms that the person is who they say they are; complete, which discloses the user's personal info; and contact, which is the only key that is persistent, and allows repeated access to current contact info.

The Personal info should only be modifiable by rescanning the document, except for contact/non-critical info, which can be changed by hand.

##	Classes:
###		ID scanner:
The ID scanner, as indicated above, is probably best implemented as a third party library or framework. It needs to not only scrap the ID for the data it needs, but also verify that a form of ID is valid and authentic. It may be best implemented as a static class, since its use is so limited and specific.

###		Face Scanner:
The Face Scanner should scan a face, using Apple's built in framework. It should verify that it is, indeed, a face, and not just an image or imported photo. Then, it should use the data collected from the ID scan to compare the user's face against the face in the ID photo, verifying that they are, indeed, the same person.

###		KeyGen:
The KeyGen is a tool that will generate the secure keys and send them to the network. It must use a secure protocol, such as RSA(least secure), DSA, or EDCSA (Most secure). This will be our communication channel with the blockchain; as a user generates a key, it will place a corresponding block on the chain with only the data for which that key is valid.

Since we want the network to be our implemented blockchain, the keygen should broadcast the key to the network so that every node is up-to-date. In the interest of keeping our hashes unique, this may hash someone's unique info to prepend the key.

###		User:
These are several fields we'll want to store in our User:
Name
Birthday
SSN?
Address*
Phone*
Photo
ID specific info (License #, passport #, etc)
Sex
Identifying features?

*=optional/dynamically changing		

# Blockchain
##	What to include in each block:
	* Hash of previous block

	* Encrypted user info (amount determined by key type)

	* Hashed key

	* Key expiration date
		(once key is expired, we can effectively deprecate this block)

	* Proof of work

	* Timestamp

Rather than search the entire blockchain to see if a key has been used before, each key will have an expiration, limiting the risk of unauthorized access and improving efficiency.
##	Communication:
		Peer to peer communication is currently the way we are implementing the nodes
## Network
We are investigating several styles of blockchain network, such as Ethereum and Hyperledger. More info is coming.

# Server
The server will be written in Go, to support high concurrency (and it also happens to be the go-to blockchain language)
##	Public API/endpoints:
While we work on developing the blockchain, or if we decide to need a server running to perform the proof-of-work, we will need some endpoints. These are:
		Query: to query a key and see if any user is associated
		Add key: to add a newly generated key

# Database
For use with the standard server, we'll want to use MongoDB, allowing a more flexible approach to modeling the DB so we can change what we need as we go.

