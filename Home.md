Welcome to the oeplatform wiki!

This is the place to aderess your questions on how to use the OEP / oedb.

***

* **Q:** How do we handle/store the token in a secure way?
* **A:** We definitely should not hard code it in our python scripts and push it to GitHub.
Concerning the question: since tokens are issued on a per user basis, each user can make his own choice of how to access it from his scripts using the API. When it comes to providing infrastructure on how to store it in code that is intended to use the API, IMHO the choice depends on the package providing the infrastructure. For oemof.db I would put a suggestion in the documentation to put the token, the path to the file containing the token or the service/username pair under which the token is stored in the keyring into the configuration file. For ego.io it looks like going with keyring is a good option if keyring is used by the package anyway. Just one thing: always provide a way to explicitly pass the key to functions using the API. That way the user has the choice of using the default way you want him to use, or he can use the way he prefers, like e.g. just reading it from a text file.
* **Source:** https://github.com/openego/oeplatform/issues/240#issuecomment-339343563

***

