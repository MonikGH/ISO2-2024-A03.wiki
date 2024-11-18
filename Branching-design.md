In this diagram we can see how our project will be branched:

<img src="https://github.com/user-attachments/assets/389bbf78-4f41-4b97-b609-718d49780986" alt="Branch diagram" width="1200">




We have a **main** branch, from which two more branches will emerge, one for the **client** system and another one for **server** system. In these two branches, the different components will be developed in an independent branch. In these branches is where all commits related to each component will be done.

For each component, we will have 5 main commits corresponding to the development phases (e.g., Requirements, Analysis, etc.). Between these, there could be intermediate commits for patches or minor changes of course. In the diagram each "bubble" represents a primary commit. Testing branches also have commits, one for each test. **Each commit must adhere to the timeline outlined in the project schedule.**

For the **testing** phase, as it is an independent development process, we have another branch emerging from each component branch in order to make unitary tests, and when it finishes, it merge again to its respective component branch. In a real context, there could be intermediate commits in these branches as shown in the diagram, but as it whould involve raising one patching version and for the sake of simplicity we will do just one single commit with the `.jar` file. From the client and server branches, when all components are merged, another branch emerges from them, these two branches called `Client Integration Testing` and `Server Integration Testing` are for realizing the integration tests. Once done, they merge back to the client/server branch. Regarding commits, the same as with the unitary tests applies here.

# Standarisation

For the sake of clarity and standardisation, we will set criteria for naming and publishing branches and commits:

* All component branches must be named `Component_N_System` being `N` the number of the component and `System` the system from where it emerges. For example, for the component number 4 of the Client system, its name would be `Component_4_Client`.
* The branches for unitary tests should be named `Component N System Testing` being `N` the number of the component and `System` the system from where it emerges. For example, for the testing of the component number 4 of the Client system, its name would be `Component 4 Client Testing`
* The 5 main commits of each component branch must be named `Component N System 'Requirements' Phase`, replacing `N` for the component number, `System` for the system the commit belongs to and `'Requirements'` for the appropriate phase. For example, for the Design phase in the component number 4 of the Server system, its name would be `Component 4 Server Design Phase`.
* For unitary tests, the commit must be named `SCN_test` with `S` being the System (client or server) and `CN` being the component. For example, for the Component 4 of the Server system, the commit should be named: `SC4_test`.
* For integration tests, the commits must be named `SI_test` with `S` being the System (client or server) and `I` indicating that it is an integration test. For example, for the Client System, the commit should be named: `CI_test`.

At first we thought about labeling the main commits, indicating its phase on the label. We thought it was a good idea, but after trying it out, we realised that we couldn't repeat names, which would make them too long and add an unnecessary complication that wouldn't really benefit us, so we decided not to use them in the end.