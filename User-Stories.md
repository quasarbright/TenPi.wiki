* As a user, I want to be able to upload an encrypted text note that only I know how to decrypt so I can be confident that nobody else can read it (not even someone with db access).
* As a user, I want to be able to decrypt a text note I created so I can read it.
* As an anonymous user, I want to be able to upload a note without an account so it can't be associated with me.
* As a user, I want to be able to create an account, associate notes with it, and view my account's notes so I can easily find all of my notes.
* As a user, I want to be able to edit the contents of a note after creating it so I can add to it or change it.
* As a user, I want to be able to use a URL to refer to a note so I can keep track of notes independently of accounts. As such, a note's URL shouldn't change, even after editing.
* As a user, I want the option to give my note a title so I can tell encrypted notes apart without decrypting them.
* As a user, I want the option to add a decryption key hint to a note so I can more easily recall a note's key. Users may have many notes with many keys, so remembering keys could be difficult.


* notes should be able to be edit-able, even if they are anonymous. for anonymous notes, if they are encrypted, the editor should have to decrypt with the correct key for it to work. this will be tricky to do safely and might not be worth it
* being able to encrypt via your account somehow would be convenient. Or having re-usable keys associated with your account. Not sure if you'd be able to do that safely though. Only reason to do it would be convenience. It will be a pain to remember keys for all the notes
* as a user, i want the option to add a key hint to make it easier to recall the key for a note