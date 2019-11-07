# DEPRECATED! This section will move to the OEP tutorial section!

Welcome to the oeplatform wiki!

This is the place to address your questions on how to use the OEP / oedb.

***

# API

* **Q:** How do I use the API?
* **A:** Follow this instructions in order to setup up an environment to use the API tutorials

1. Download and install [Anaconda](https://www.anaconda.com/download/) with Python 3
1. Download the file [requirement_oep-api.yml
](https://github.com/OpenEnergyPlatform/examples/tree/master/api/requirement_oep-api.yml) from this GitHub
   * By downloading the full repository in your Git
   * Or by: click on file -> click 'Raw' (located top left beside 'Blame' and 'History'. -> right click with mouse -> save site as ... -> select location and save
1. Create a new [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands) using the file `conda env create --name oep-api -f ENTER_PATH_HERE\requirement_oep-api.yml`
1. Activate the new env `activate oep-api`

1. Register to the [openmod Wiki](https://wiki.openmod-initiative.org/wiki/Main_Page) and create an [openmod profile](https://wiki.openmod-initiative.org/index.php?title=Special:UserLogin&returnto=Main+Page)
1. Login on [OEP](https://openenergy-platform.org/user/login/?next=/) and click your user name and receive your **token**

1. Download the Jupyter Notebook [ Tutorials](https://github.com/OpenEnergyPlatform/examples/tree/master/api)
   * By downloading the full repository in your Git (which you might already have done)
   * Or by: click on file -> click 'Raw' (located top left beside 'Blame' and 'History'. -> right click with mouse -> save site as ... -> select location and save
1. Start a Jupyter Notebook with `jupyter notebook`

1. Enjoy the API tutorials

***

* **Q:**
* **A:**
* **Source:**

***

* **Q:** How do we handle/store the token in a secure way?
* **A:** We definitely should not hard code it in our python scripts and push it to GitHub.
Concerning the question: since tokens are issued on a per user basis, each user can make his own choice of how to access it from his scripts using the API. When it comes to providing infrastructure on how to store it in code that is intended to use the API, IMHO the choice depends on the package providing the infrastructure. For oemof.db I would put a suggestion in the documentation to put the token, the path to the file containing the token or the service/username pair under which the token is stored in the keyring into the configuration file. For ego.io it looks like going with keyring is a good option if keyring is used by the package anyway. Just one thing: always provide a way to explicitly pass the key to functions using the API. That way the user has the choice of using the default way you want him to use, or he can use the way he prefers, like e.g. just reading it from a text file.
* **Source:** https://github.com/openego/oeplatform/issues/240

***

