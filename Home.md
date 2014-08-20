# Target
We want to define an interoperability API that enables mail providers to exchange keys and encrypted mails of their users:
* The API can be used to retrieve public keys of all users of the targeted domain/provider.
** It should not be possible to find out anything about the users of the targeted provider
* The API can be used to deliver secure messages including attachments
** Messages should be encrypted completely (including subject line)
** No meta data should be leaked
* The API should ideally be focused on a very small set of algorithms

# Participants
The following providers are the drivers behind this API:
* Tutanota
* Lavaboom

Feel free to add your service to the list, if you like to participate!

# Basics
* REST/JSON based API
* The API must be versioned 
* Binary (attachment) uploads via simple POST
* The REST endpoints will be available at intermail.[tutanota|lavaboom].tld

# Lavaboom Status
TODO

# Tutanota Status
Used algorithms:
* RSA 2048 (ECB/OAEPWithSHA-256AndMGF1Padding)
* AES 128 (AES/CBC/PKCS5Padding)