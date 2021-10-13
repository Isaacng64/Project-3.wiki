Each package within the scratch org will extend from one Dev Hub. 
EACH INDIVIDUAL PACKAGE MUST BE VERSIONED FROM THE SAME DEV HUB FOR EVERY VERSION!
(Packages are connected to the dev hub that creates them.)

Creating a package

1. Create a fresh new organization. 
2. Enable Dev Hub from the settings. 
3. In vs code create a project using SFDX and authorize the dev hub. 
4. Create scratch org from the project. 
5. Create the package using the command line: sfdx force: package:create -n PackageName -t Unlocked -r Path -d "Description"
6. Change the default to true for the package created in sfdx-project.json. 
7. Delete forceapp. 

Versioning Package

1. Push and pull any changes. 
2. Version the package using the command line: sfdx force: package:version:create -p Package -x -w 10

Releasing Package 

1. Release the package using the command line: sfdx force: package:version:promote --package "PackageName@<version>
-- <version> example: 1.3.0-7

Installing Package

1. Install the package using the command line: sfdx force: package:install --package "PackageName@<version> --targetusername jaredn@salesforce.com

Alternate solution: 

https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_pkg_install_pkg_ui.htm

Collaboration

1. Each team needs one person responsible for working on the package. 
2. Each team will have the team main branch, where package manager will push the scratch org.
3. Each member of the team will have their own branch, cloned from the team's main branch. 
4. Once sufficient progress has been made, the members will merge their own branch to the team's main branch. 
5. Delete the individual branches (please don't delete the main!). 
6. Designated package manager will pull from the team's main branch.
7. Version the package from the team's main branch, and push to the team's main branch. 
8. Clone from the team's main branch and continue working from there. 
9. Repeat the process until the package is ready for release. 



