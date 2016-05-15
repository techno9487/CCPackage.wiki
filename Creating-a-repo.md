# Creating a repo

Creating a repo for CCPackage is really simple, all you need is a http/https accessible folder on-line somewhere and a text editor.

**These are the steps you need to take in order for you repo to work**
1. Create manifest file in repo root folder
2. Update manifest with each new package
3. Add repo to CCPackage cache

For the following example I will use the main CCPackage repo
### Creating the manifest file
The first thing you will need to do is create the manifest file in your repo's root directory start by creating a file called `manifest` in the root directory and add the following.

    {
        packages={
            
        },
    }

this creates the blank manifest file

### Adding packages to a repo
In the main repo i have a package called test.pkg, so I must add:
    
    test={
        addr="https://raw.githubusercontent.com/techno9487/CCPackage/master/repo/test.pkg",
        type="github",
    }

so the file now looks like:

    {
	    packages={
		    test={
			    addr = "https://raw.githubusercontent.com/techno9487/CCPackage/master/repo/test.pkg",
			    type="github",
		    },
	    },
    }

### Add repo to CCPackage
There are two ways you can go about doing this:
* Fork the repo add it to the pkg-list file then submit a pull request
* Share the repo link with freinds or on the CC forums

The first option I would only recomend if you have a really big project as it requires me check the program out to make sure its not going to do anything malicious.

The second option however is dead simple to do. Simply run this command on your Computer craft computer:

`pkg add <name> <address>`

where name is a name for the repo and address is the repo's address.

My repo address is:
`https://raw.githubusercontent.com/techno9487/CCPackage/master/repo`

Therefore I would run:
`pkg add me https://raw.githubusercontent.com/techno9487/CCPackage/master/repo`