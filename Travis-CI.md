# Travis and Github 

When a new Pull Request is created, Travis-CI will automatically : 

* Build the app (iso prod configuration)
* Launch all unit test
* Start a "fake" back-office
* Open a connection to SauceLab in order to Launch all e2e test in a windows7 environment with Firefox 54

And give a feedback in github if somethings wrong.
In any case of failure the Pull Request will not be mergeable until the developer fix it.

# How To

### REQUIREMENTS 

- Travis account (actual : Benoît Werquin github's account)
- Open SauceLab account (actual : Benoît Werquin gmail account)

### Configuration : 

#### Active Travis-CI repository

* Connect to Travis account
** Flick the repository switch on
** Add [.travis.yml](https://github.com/InseeFr/Pogues/blob/zenika-dev/.travis.yml) file to your repository

* Configure SauceLab Access
** Add 
