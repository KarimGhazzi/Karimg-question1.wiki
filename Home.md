Welcome to the Karimg-question1 wiki!

# INTRODUCTION
# Objective
We need to implement several changes to the bank account management system. Before going live in production, the webapp is placed into a UAT environment for testing

# New capabilities and characteristics
* Adding a homepage to the root url
* Add a new field "country" when creating a new account
* Create functional and unit tests for the code of the backend API
* Select the branch-based workflow approach Git-hub flow.
* To be able to monitor, we should use Azure Application Insights
* Create a UAT environment to test the application and its features before being made available.

# Constraints
* Choosing an area was difficult, as many students were picking the same areas, which was causing difficulties when deploying
* We had to deploy every day, as our deployments were regularly removed.
* The installation of all necessary files was difficult, as in some cases there were problems with the versions of our dependencies.

# GENERAL SYSTEM DESCRIPTION
# System
To implement the banking system software, we need:
* Fe: What the website will look like
* Be: Almost everything that happens behind what users see
* Infra: Azure deployment, and it will have 3 environments
* Local: Runs on the computer you are using
* UAT: User Acceptance Testing
* Development: Azure

# System Architecture Design
# Be
The yml file is very important, as it handles the deployment of the environments.
The init file is important, as it will choose the right deployment environment, builds the DBs, and connects the webapp to the application insights.
It also contains the code of the backend APIs.

# Fe
A yml file on the Fe will be used to deploy both the development and UAT environments. Launch.json and tasks.json are also used for local development and are important files for the Fe. The webapps src will contain the visual elements for the website. The routes will be listed in the index.js file.
We also have 3 .env files for the environments with these variables:
NODE_ENV, VUE_APP_ROOT_URL, VUE_APP_ENV_VAR_FILE_NAME

# Infra
There is also a yml file that is very important here: it gives the specifications for the UAT and DEV environments. In this part, we also specify the location, which is in the parameters files for both environments

# RELEASE STRATEGY AND ENVIRONMENTS DESIGN
We have to check the yml files for all three repositories, to add their variables and secrets to their respective github repositories(this creates a github workflow). When we make edits in VSCode, we need to commit and oush them to activate the workflows and make sure everything is working fine. If it's not, it will give you the error on github and you can go back to fix it in VSCode yourself. All of this allows us to connect our code to Azure

# FUNCTIONAL REQUIREMENTS
* Dev environment and app deployment to Azure
* Develop tests for the UAT environment(functional and unit)
* DB to store data about the users
* Setup of github procedure to join everything together
* Git, Node.js, Python, Flask, SQLAlchemy, SQLLite, Visual Studio Code, GitHub, an Azure subscription, and an Azure Service Principal are required and may need to be manually installed
* To create new features, we need a branching and release strategy

# INTERFACE REQUIREMENTS
The user needs to be able to access either the Skull page or the Accounts page with a button. The user can also return from the skull to either the homepage or the accounts page. Users will also be able to add bank accounts, edit them, and delete them. All of this will update the DB. 

# NON-FUNCTIONAL REQUIREMENTS
# System Maintenance and Support
Some of the most important things to have a good banking system are:
* Keeping the DB updated and secure
* Allowing all users to access the webapp with no problem at any time of day
* Making sure the user knows that their data is safe and secure.

# SOFTWARE MODELLING
# Use case and Sequential Model
| Use Case Name | Register User|
| --- | --- |
| Summary | Bank webapp that allows users to create a bank account, add their name, their preferred currency, and where they're from. They can later edit this account, or delete it if necessary |
| Basic Flow | The first thing the user does is access the home page. After that, he can press on the accounts button to enter the accounts page. Once inside, if there is no existing account, he should click on add account. Once that is done, he should enter his name, preferred currency, and where he is from. After this, he creates and establishes the account and the DB is updated. If he wants to edit his account, he should press on the edit button. He can also try to delete his account if that is necessary. He can finally return to the homepage when he is done. |
| Alternative Flows | The user can also decide not to go to accounts and can access the skull page. He can read what is says to get more information, and then go back to the homepage or to accounts by clicking the homepage or accounts button respectively. |
| Preconditions | Users need to have access to our bank before going through any of the steps mentioned earlier|
| Postconditions | The user can now navigate through the homepage, the skull, and create and delete accounts inside the accounts page |

# SQA REQUIREMENTS
Test plan
We need tests to make sure that the webapp is functioning properly. These tests are used to make sure we are providing users with safe software. Functional tests are carried out to check overall functioning across business requirements, while unit teste are carried out on a particular webapp component to ensure it it working the way we want it to. 

We have 5 unit tests: test_create_account, test_update_account_status, test_update_account_balance, test_account_initial_balance, test_account_update_balance
We have 5 functional tests: test_get_accounts, test_dummy_wrong_path, test_create_account, test_update_account, test_delete_account

For the functional tests, the new ones make sure that the account is updated correctly by assigning an account id, putting the response with an imaginary account, and asserting the response to make sure everything works properly. The second new test makes sure that the deleting account functionality works properly by assigning an id to an account, deleting it, and asserting to make sure accounts are deleted properly. 

For the additional unit tests, the updating account status is tested by creating an active account and then turning it off. The initial balance is also tested by setting it to 0.0 and the updating balance is tested by adding and subtracting to the balance and comparing the values to the desired ones. 

