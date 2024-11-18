In this page of the wiki the objective is to have a record of all modifications of the project wiki. It is important to emphasise that we are explaining **modifications,** not **additions** to the wiki.

# Branching design

## Version 1 → Version 2
### Justification for the update

After one of the lab sessions and a tutorial with the teacher, we came to the conclusion that several aspects of the project were not correctly oriented. We have set up two closed systems, which will simplify things, and this directly affects branching:

* Now we don't have a develop branch, we have one for the client and one for the server, where the components for each are developed independently.
* The organisation of commits remains almost the same, and the diagram now shows better that commits don't have to be done at exactly the same time, as long as deadlines are met.
* The standarization remains exactly the same.

Version 1 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Branching-design/716ef6697ef76f5f1468e4cb614cf07b49a69bd5).

## Version 2 → Version 3
### Justification for the update

After having the testing theory class, now we know that the testing process is an individual development and must be implemented like that. Now we have independent branches for unitary tests and for integration tests. This is all explained in the Version 3 of the branching page.

Version 2 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Branching-design/a2009d2dd5cd8dee91f7e5fac1fcea54cb943528).

## Version 3 → Version 4
### Justification for the update

We realized that the diagram and the standarisation of the testing phase was not correct, we were not taking in count the system the component belongs when creating its branch and as we are not making intermediate commits for testing phases, the number of the test in the commit name has been removed. Furthermore, the explanation of the testing part was not complete, we did not mention what should happen with the intermediate commits of the testing branches. All of this has been fixed now.

Version 3 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Branching-design/1ec4fb7d71bd733e89ee27d07b433609147e1f3d).

# Iteration #0

## Version 1 → Version 2

### Justification for the update

The original explanation of the use cases was overly lengthy and complex, which could potentially hinder understanding. Therefore, we decided to revise it by adopting a more concise, clearer, and visually appealing approach. The use cases are now presented in a structured format using tables, making the information easier to follow.

Additionally, we realized that we had not included the client-server paradigm, which has now been incorporated into the design. Moreover, the project agenda was initially incomplete, so we must upadate it to ensure it reflects all the necessary milestones and deliverables.

Version 1 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230/b7036d687aa908fc42fa737d4639bb9ee296d38a).

---

## Version 2 → Version 3

### Justification for the update

After reviewing all priorities stated we agreed to change some of them and stablished a final agreement. We have also removed the CRUD operation respecting to each one of the requirements for simplicity, leaving only the priority number and added a new line explaining that we have used CRUD to assign the priorities.

Version 2 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230-(v2.0)/80dd9cbfea259ae5c71c981c6f88e54a95ecf598).

---

## Version 3 → Version 4

### Justification for the update

A new member has been added to the project planification, so the whole workflow had to be changed:

The components has been reasigned to the members of the group, removing one from three of members to be assigned to the new one. There are two members who have kept three components. These members have been selected taking into account the tasks they had in the project apart from the components themselves.

We have also changed the stimated time for some components after realizing that the initial stimation we did was not really accurate.

Version 3 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230-(v3.0)/ff8750e19230ff77e481e03b7fc05bd7deb0f18c).

---

## Version 4 → Version 5

### Justification for the update

First of all, we have decided to change the way we state versions of the wiki pages. Now we will not indicate it on the title because once you change it, you cannot access the last version unless you saved its link, so from now on the title will not include the version, it will be included in the description of the changes commit. By doing this, we can keep all versions visible directly in the revision option of github so it is not necessary to access this page everytime.

After one of the lab sessions and a tutorial session with the teacher, we came to the conclusion that several aspects of the project were not correctly oriented. We had too many client systems, one for each type of user and then a unique server system, which does not make any sense. We have unified the client system into a single closed one and removed the others. This changes are stated in the iteration #0 wiki page by removing all use case diagrams and replacing them with a single client system one.

We also thought that to implement the client-server paradigm we could use ZeroC-Ice, so we stated it in the wiki too.

FInally, we noticed that the Versioning was not correct, so we remodeled it having only patch-level changes in the different versions.

Version 4 can be found [here](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230-(v4.0)/8c44ff1da248e2b4dc6a2ad62c06640759d3c522).